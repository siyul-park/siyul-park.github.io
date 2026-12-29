---
title: "인덱스를 지원하는 인메모리 도큐먼트 DB 만들기"
date: 2024-01-14 12:00:00 +0900
categories: "database"
tags: ["database", "mongodb", "golang"]
---

[uniflow](https://github.com/siyul-park/uniflow)는 Stand-Alone 실행과 효과적인 테스트를 위해 인메모리 도큐먼트 데이터베이스인 `memdb`를 제공합니다. 개발 및 테스트 환경에서 `mongodb`를 대신해, 빠르고 간편하게 환경을 꾸릴 수 있도록 만든 것입니다.

예전에는 테스트 환경에서도 `mongodb`를 썼습니다. 테스트끼리 서로 영향을 주지 않도록 테스트마다 `mongodb` 인스턴스를 따로 띄웠습니다. 속도를 높이려고 인스턴스 풀과 `memory` 모드까지 써 봤지만, 새 `mongodb` 인스턴스를 만드는 데 시간이 오래 걸려 원하는 성능은 나오지 않았습니다.

```shell
BenchmarkCollection_InsertOne-4    	       1	1412007646 ns/op	  896992 B/op	    4648 allocs/op
BenchmarkCollection_InsertMany-4   	       7	 195963402 ns/op	 6438740 B/op	  119611 allocs/op
BenchmarkCollection_UpdateOne-4    	     328	   3257259 ns/op	   13387 B/op	     205 allocs/op
BenchmarkCollection_UpdateMany-4   	      31	  39023772 ns/op	   17394 B/op	     249 allocs/op
BenchmarkCollection_DeleteOne-4    	     561	   3238568 ns/op	    7004 B/op	      83 allocs/op
BenchmarkCollection_DeleteMany-4   	      38	  37795620 ns/op	   10713 B/op	     129 allocs/op
BenchmarkCollection_FindOne/With_Index-4         	    2521	    426688 ns/op	   10949 B/op	     136 allocs/op
BenchmarkCollection_FindOne/Without_Index-4      	     884	   1300319 ns/op	   10998 B/op	     139 allocs/op
BenchmarkCollection_FindMany/With_Index-4        	    2980	    561747 ns/op	   10629 B/op	     131 allocs/op
BenchmarkCollection_FindMany/Without_Index-4     	     516	   2980139 ns/op	   10657 B/op	     134 allocs/op
BenchmarkServerAndRelease-4                      	       1	1439755650 ns/op	  532400 B/op	    3858 allocs/op
```

개발 환경에서도 `mongodb` 인스턴스를 따로 띄우는 일이 번거로웠습니다. 개발 서버 사양이 넉넉하지 않아 `mongodb`를 돌리는 것 자체가 부담이었습니다. 탐색적 테스트나 데모를 위해 잠깐 넣은 데이터가 다음 실행 때까지 그대로 남아 있는 것도 불편했습니다.

임베디드 인메모리 데이터베이스가 필요하다는 생각이 들어 `sqlite`를 비롯한 여러 구현체를 살펴봤습니다. 눈에 띄는 프로젝트도 몇 개 있었지만, 하나같이 통합하기 번거로웠고 `mongodb`에서 쓰는 기능을 모두 지원하지도 않았습니다.

그러다 인메모리 도큐먼트 데이터베이스를 직접 만들어 보고 싶다는 욕심이 생겼습니다. 그렇게 개발 및 테스트 환경에서 빠르고 간편하게 쓸 수 있는 인메모리 도큐먼트 데이터베이스, `memdb`를 만들게 되었습니다.

`memdb`는 `mongodb` 클라이언트를 참고해 만든 데이터베이스 인터페이스를 구현합니다. 이 인터페이스는 데이터베이스 벤더와 상관없이 정의되어 있어서, 비즈니스 코드가 특정 벤더에 묶이지 않게 해 줍니다. `mongodb`나 앞으로 지원할 다른 데이터베이스도 같은 인터페이스를 구현합니다. 

```go
type Collection interface {
	Name() string

	Indexes() IndexView

	Watch(ctx context.Context, filter *Filter) (Stream, error)

	InsertOne(ctx context.Context, doc *primitive.Map) (primitive.Value, error)
	InsertMany(ctx context.Context, docs []*primitive.Map) ([]primitive.Value, error)

	UpdateOne(ctx context.Context, filter *Filter, patch *primitive.Map, options ...*UpdateOptions) (bool, error)
	UpdateMany(ctx context.Context, filter *Filter, patch *primitive.Map, options ...*UpdateOptions) (int, error)

	DeleteOne(ctx context.Context, filter *Filter) (bool, error)
	DeleteMany(ctx context.Context, filter *Filter) (int, error)

	FindOne(ctx context.Context, filter *Filter, options ...*FindOptions) (*primitive.Map, error)
	FindMany(ctx context.Context, filter *Filter, options ...*FindOptions) ([]*primitive.Map, error)

	Drop(ctx context.Context) error
}

type IndexView interface {
	List(ctx context.Context) ([]IndexModel, error)
	Create(ctx context.Context, index IndexModel) error
	Drop(ctx context.Context, name string) error
}

type IndexModel struct {
	Name    string
	Keys    []string
	Unique  bool
	Partial *Filter
}
```

처음 인터페이스를 설계할 때는 `interface{}`로 모든 타입을 받았습니다. 그런데 수많은 타입에 하나하나 대응해야 했고, `reflection`을 쓰다 보니 성능도 떨어졌습니다. 그래서 `BSON`과 비슷하게 `Boolean`, `Integer`, `Float`, `String`, `Map`, `Slice`, `Binary`를 명확히 정의했습니다. 이 타입들은 공통 인터페이스인 `primitive.Value`를 구현합니다. 자원을 공유하면서 생기는 문제를 줄이고 `Map`의 키로도 안전하게 쓸 수 있도록 `immutable`하게 설계했습니다.

```go
type Value interface {
	Kind() Kind    
	Compare(v Value) int 
	Interface() any
}
```

문서를 저장하고 인덱싱하는 방법으로 처음 떠올린 것은 해시 맵이었습니다. 해시 맵으로는 인덱스 유니크 스캔 말고 다른 스캔 방식을 지원하기 어렵습니다. 하지만 실제로는 같은 값을 찾는 경우가 대부분이라 다른 스캔 방식이 크게 필요하지 않았습니다. 개발이나 테스트 때는 데이터가 적으니 해시 충돌도 드물 거라고 예상했습니다. 게다가 `go`가 기본으로 제공하는 `map`을 그대로 쓸 수 있어 개발도 쉬웠습니다.

문서를 탐색하기 위해서는, `SQL`의 `WHERE` 절을 `AST`로 바꾼 것과 비슷한 `Filter`를 `Example`로 변환했습니다. `Example`은 인덱스 키와 그 값을 담은 `map`으로, 찾고 싶은 문서의 부분 집합입니다. `Filter`를 `Example`로 바꾼 다음, 이를 바탕으로 인덱스를 어떻게 탐색할지 정합니다. 인덱스 유니크 스캔만 잘 되면 된다고 보고, 이런 단순한 구조로도 인덱스를 탐색할 수 있으리라 생각했습니다.

```go
type Filter struct {
	OP       OP
	Key      string
	Value    primitive.Value
	Children []*Filter
}

type Example *primitive.Map

func FilterToExample(filter *Filter) Example {
	// ...
}
```

아쉽게도 이 설계는 오히려 구조를 매우 복잡하게 만들었습니다. 

`Filter`를 `Example`로 바꾸는 과정과 그걸로 인덱스를 탐색하는 과정이 자연스럽게 이어지지 않았습니다. 코드는 복잡해졌고 오류도 여럿 생겼습니다. 게다가 `Example`은 동등 비교만 지원하는 구조라서 다른 인덱스 스캔을 지원하기도 어려웠습니다.

해시 맵을 쓰기로 한 결정도 처음에는 괜찮았습니다. 하지만 모든 타입을 받는 대신 `primitive.Value`를 쓰게 되면서 네이티브 해시 맵을 쓰기 어려워졌습니다. `primitive.Value`에 해시 함수를 추가하고 하위 타입마다 해시 함수를 구현해야 했고, 새 타입 하나를 추가하는 데도 시간이 많이 들었습니다.

추상 계층 없이 인터페이스를 그대로 구현한 것도 문제였습니다. 데이터 처리 로직이 `Collection`과 `IndexView`에 흩어졌고, 두 컴포넌트가 서로 강하게 얽히면서 데이터 처리 과정이 더 복잡해졌습니다.

결국 가독성은 심각하게 떨어졌고, 인덱스를 쓰면 비정상적으로 느려졌습니다. 읽기 성능마저 `mongodb`보다 나빴습니다.

```shell
BenchmarkCollection_FindOne/with_index-4         202    6776052 ns/op   211865 B/op    6044 allocs/op
BenchmarkCollection_FindOne/without_index-4      849    1325947 ns/op    27821 B/op     839 allocs/op
```

코드를 더 이해하기 쉽고 간결하게 다듬고 성능도 끌어올리려면, 리팩토링과 설계 변경이 필요했습니다.

### 다시 처음으로

원점으로 돌아가 가장 간결하고 단순한 구현부터 다시 시작해 보겠습니다. 

먼저 제대로 동작하지 않는 인덱스를 걷어 냈습니다. 그리고 데이터 관리 연산을 스토리지 계층으로 분리해 응집도를 높이고, 표현 계층과도 떼어 놓았습니다.

```go
type Section struct {
	data *treemap.Map
	mu   sync.RWMutex
}

func (s *Section) Set(doc *primitive.Map) (primitive.Value, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	id, ok := doc.Get(keyID)
	if !ok {
		return nil, errors.WithStack(ErrPKNotFound)
	}

	if _, ok := s.data.Get(id); ok {
		return nil, errors.WithStack(ErrPKDuplicated)
	}

	s.data.Put(id, doc)

	return id, nil
}

func (s *Section) Delete(doc *primitive.Map) bool {
	// ...
}

func (s *Section) Range(f func(doc *primitive.Map) bool) {
	// ...
}
```

```go
func (c *Collection) FindMany(_ context.Context, filter *database.Filter, opts ...*database.FindOptions) ([]*primitive.Map, error) {
	// ...

	match := parseFilter(filter)

	var docs []*primitive.Map
	c.section.Range(func(doc *primitive.Map) bool {
		if match == nil || match(doc) {
			docs = append(docs, doc)
		}
		return len(sorts) > 0 || limit < 0 || len(docs) < limit+skip
	})

	if skip >= len(docs) {
		return nil, nil
	}
	if len(sorts) > 0 {
		compare := parseSorts(sorts)
		sort.Slice(docs, func(i, j int) bool {
			return compare(docs[i], docs[j])
		})
	}
	docs = docs[skip:]
	if limit >= 0 && len(docs) > limit {
		docs = docs[:limit]
	}

	return docs, nil
}
```

단순해진 데이터베이스 모델은 기본 키와 문서를 맵에 저장하고, 모든 문서를 훑어 조건에 맞는 문서를 찾습니다. 기본 키로 검색할 때조차 모든 문서를 훑습니다.

### 인덱싱과 역 인덱싱

이 단순하지만 기본만 갖춘 데이터베이스를 개선해 봅시다. 모든 문서를 순회하는 대신 인덱스를 쓰면 문서를 훨씬 효율적으로 찾을 수 있습니다.

인덱스는 트리로 구현했습니다. 브랜치 노드에는 인덱스 키 값을, 리프 노드에는 기본 키를 저장합니다. 앞서 쓴 해시 맵과 달리 각 노드는 `red-black tree`로 만들었습니다. `b+ tree`가 더 알맞은 경우도 있었지만, 마땅한 라이브러리를 찾지 못해 `red-black tree`를 골랐습니다. 트리를 쓰니 `primitive.Value`에 있던 해시 함수를 없애고, `Filter`와 일치하는지 확인할 때 쓰던 비교 연산으로 대신할 수 있었습니다.

```go
type Section struct {
	data        *treemap.Map
	indexes     []*treemap.Map // []map[index key]...[]primary key
	constraints []Constraint
	mu          sync.RWMutex
}
```

다음으로 인덱스의 제약 조건인 `Constraint`를 정의했습니다. `IndexModel`과 비슷하지만, 스토리지 계층에 필요한 세부 정의를 담고 있습니다. 복합 인덱스(Composite Index), 유니크 인덱스(Unique Index), 부분 인덱스(Partial Index)도 지원합니다.

```go
type Constraint struct {
	Name    string
	Keys    []string
	Unique  bool
	Partial func(*primitive.Map) bool
}
```

인덱싱은 트리를 따라 내려가며 인덱스 키에 맞는 노드를 만들고, 리프 노드에 도착하면 그곳에 기본 키를 넣는 과정입니다. 유니크 인덱스인데 리프 노드에 기본 키가 두 개 이상 들어 있으면 충돌이 일어납니다.

이 과정의 시간 복잡도는 O(N * D * log(K))입니다. N은 `Constraint`의 수이고, D는 각 `Constraint`의 키 개수, 즉 인덱스의 깊이입니다. K는 인덱스 노드에 저장된 고유한 키의 개수, 즉 카디널리티입니다.

```go
func (s *Section) index(doc *primitive.Map) error {
	id, ok := doc.Get(keyID)
	if !ok {
		return errors.WithStack(ErrPKNotFound)
	}

	for i, constraint := range s.constraints {
		partial := constraint.Partial
		if partial != nil && !partial(doc) {
			continue
		}

		cur := s.indexes[i]

		for i, k := range constraint.Keys {
			value, _ := primitive.Pick[primitive.Value](doc, k)

			c, _ := cur.Get(value)
			child, ok := c.(*treemap.Map)
			if !ok {
				child = treemap.NewWith(comparator)
				cur.Put(value, child)
			}

			if i < len(constraint.Keys)-1 {
				cur = child
			} else {
				child.Put(id, nil)

				if constraint.Unique && child.Size() > 1 {
					s.unindex(doc)
					return errors.WithStack(ErrIndexConflict)
				}
			}
		}
	}

	return nil
}
```

역 인덱싱은 문서가 만든 키를 인덱스에서 지우는 과정입니다. 인덱싱처럼 인덱스를 타고 리프 노드까지 내려가 그 리프 노드의 기본 키를 지웁니다. 그런 다음 경로를 거슬러 올라가며 비어 있는 노드를 삭제합니다.

역 인덱싱의 시간 복잡도도 인덱싱과 같은 O(N * D * log(K))입니다.

```go
func (s *Section) unindex(doc *primitive.Map) {
	id, ok := doc.Get(keyID)
	if !ok {
		return
	}

	for i, constraint := range s.constraints {
		cur := s.indexes[i]

		paths := []*treemap.Map{cur}
		keys := []primitive.Value{nil}

		for i, k := range constraint.Keys {
			value, _ := primitive.Pick[primitive.Value](doc, k)

			c, _ := cur.Get(value)
			child, ok := c.(*treemap.Map)
			if !ok {
				paths = nil
				keys = nil

				break
			}

			paths = append(paths, child)
			keys = append(keys, value)

			if i < len(constraint.Keys)-1 {
				cur = child
			} else {
				child.Remove(id)
			}
		}

		for i := len(paths) - 1; i >= 0; i-- {
			child := paths[i]

			if child.Empty() && i > 0 {
				parent := paths[i-1]
				key := keys[i]

				parent.Remove(key)
			}
		}
	}
}
```

### 인덱스 스캔

이제 만들어 둔 인덱스를 탐색해 문서를 찾아보겠습니다. 인덱스 키가 최소값과 최대값 사이에 있는 하위 인덱스 노드들을 합쳐 새 인덱스를 만듭니다. 이렇게 인덱스의 깊이를 한 단계씩 줄이면서 후보를 좁혀 나갑니다.

범위 안의 키를 찾기 위해 인덱스 전체를 탐색했습니다. 이웃 노드끼리 연결된 `b+ tree` 같은 자료구조를 쓰면 인덱스 범위 스캔(Index Range Scan)을 지원해 더 효율적으로 탐색할 수 있습니다.

이렇게 구현한 인덱스 풀 스캔(Index Full Scan)의 시간 복잡도는 평균 O(K)입니다. 다만 최악의 경우에는 하위 인덱스를 병합해야 해서 O(D * K)가 됩니다.

```go
func (s *Section) Scan(name string, min, max primitive.Value) (*Sector, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()

	for i, constraint := range s.constraints {
		if constraint.Name != name {
			continue
		}

		sector := &Sector{
			keys:  constraint.Keys,
			data:  s.data,
			index: s.indexes[i],
			mu:    &s.mu,
		}
		return sector.Scan(constraint.Keys[0], min, max)
	}

	return nil, false
}
```

```go
func (s *Sector) Scan(key string, min, max primitive.Value) (*Sector, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()

	if len(s.keys) == 0 || s.keys[0] != key {
		return nil, false
	}

	index := treemap.NewWith(comparator)

	s.index.Each(func(key, value any) {
		k := key.(primitive.Value)
		v := value.(*treemap.Map)

		if (min != nil && primitive.Compare(k, min) < 0) || (max != nil && primitive.Compare(k, max) > 0) {
			return
		}

		v.Each(func(key, value any) {
			if v, ok := value.(*treemap.Map); ok {
				if old, ok := index.Get(key); ok {
					value = deepMerge(old.(*treemap.Map), v)
				}
			}
			index.Put(key, value)
		})
	})

	return &Sector{
		data:  s.data,
		keys:  s.keys[1:],
		index: index,
		mu:    s.mu,
	}, true
}
```

최소값과 최대값이 같다면 인덱스 풀 스캔 대신 O(log(K))인 인덱스 유니크 스캔(Index Unique Scan)을 써서 더 빨리 결과를 찾도록 개선할 수 있습니다. 

```go
func (s *Sector) Scan(key string, min, max primitive.Value) (*Sector, bool) {
	// ...

	if min != nil && max != nil && primitive.Compare(min, max) == 0 {
		value, ok := s.index.Get(min)
		if !ok {
			value = treemap.NewWith(comparator)
		}

		return &Sector{
			data:  s.data,
			keys:  s.keys[1:],
			index: value.(*treemap.Map),
			mu:    s.mu,
		}, true
	}

	// ...
}
```

좁혀진 인덱스 범위 안의 모든 문서를 순회하려면 리프 노드까지 내려가며 노드를 모두 병합합니다. 그리고 리프 노드에 저장된 기본 키로 문서를 찾습니다.

인덱스 범위 안의 모든 문서를 순회하는 시간 복잡도는 O(D * K)입니다.

```go
func (s *Sector) Range(f func(doc *primitive.Map) bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()

	sector := s
	for len(sector.keys) > 0 {
		sector, _ = sector.Scan(sector.keys[0], nil, nil)
	}

	for iterator := sector.index.Iterator(); iterator.Next(); {
		key := iterator.Key()
		doc, ok := s.data.Get(key)
		if ok {
			if !f(doc.(*primitive.Map)) {
				break
			}
		}
	}
}
```

### 실행 계획

이제 `Filter`를 바탕으로 인덱스를 어떻게 탐색할지 정해야 합니다.

`Example`과 달리 `executionPlan`은 인덱스를 어떻게 탐색할지 명확하게 정합니다. 덕분에 여기저기 흩어져 있던 암묵적인 개념을 드러내고, 관련 로직을 한곳에 모아 복잡성을 줄일 수 있었습니다. 관심사도 분리되어 훨씬 유연한 구조가 되었습니다.

`executionPlan`은 특정 인덱스 키의 범위와, 다음에 실행할 `executionPlan`을 가집니다.

```go
type executionPlan struct {
	key  string
	min  primitive.Value
	max  primitive.Value
	next *executionPlan
}
```

인덱스 키와 `Filter`를 바탕으로 알맞은 `executionPlan`을 만들 수 있습니다.

`AND` 연산자는 모든 자식의 탐색 범위가 겹치는 부분, 즉 교집합으로 병합합니다. `EQ`, `GT`, `GTE`, `LT`, `LTE` 연산자는 인덱스 키와 `Filter`의 키가 일치하면 그 키로 인덱스를 탐색합니다. 일치하지 않는 나머지 키는 전체 영역을 순회합니다.

```go
func newExecutionPlan(keys []string, filter *database.Filter) *executionPlan {
	if filter == nil {
		return nil
	}

	var plan *executionPlan

	switch filter.OP {
	case database.AND:
		for _, child := range filter.Children {
			plan = plan.intersect(newExecutionPlan(keys, child))
		}
	case database.EQ, database.GT, database.GTE, database.LT, database.LTE:
		var pre *executionPlan
		for _, key := range keys {
			var cur *executionPlan
			if key != filter.Key {
				cur = &executionPlan{
					key: key,
				}
			} else {
				value := filter.Value

				var min primitive.Value
				var max primitive.Value
				if filter.OP == database.EQ {
					min = value
					max = value
				} else if filter.OP == database.GT || filter.OP == database.GTE {
					min = value
				} else if filter.OP == database.LT || filter.OP == database.LTE {
					max = value
				}

				cur = &executionPlan{
					key: key,
					min: min,
					max: max,
				}
			}

			if pre == nil {
				plan = cur
			} else {
				pre.next = cur
			}
			pre = cur

			if cur.min != nil || cur.max != nil {
				break
			}
		}
		if pre != nil && pre.min == nil && pre.max == nil {
			plan = nil
		}
	}

	return plan
}
```

반대로 범위를 좁히지 않고 넓혀서 병합해야 할 때도 있습니다. 연산자가 `IN`이나 `OR`이면 모든 자식의 탐색 범위를 아우르도록 합집합으로 병합합니다. 인덱스 루스 스캔(Index Loose Scan)을 지원하면 더 효율적이겠지만 지금은 고려하지 않겠습니다.

```go
func newExecutionPlan(keys []string, filter *database.Filter) *executionPlan {
	// ...

	switch filter.OP {
	case database.AND:
		// ...
	case database.OR:
		for _, child := range filter.Children {
			plan = plan.union(newExecutionPlan(keys, child))
		}
	case database.IN:
		value := filter.Value.(*primitive.Slice)
		for _, v := range value.Values() {
			plan = plan.union(newExecutionPlan(keys, database.Where(filter.Key).EQ(v)))
		}
	case database.EQ, database.GT, database.GTE, database.LT, database.LTE:
		// ...
	}

	return plan
}
```

### 문서 검색

이제 `Filter`가 주어지면 인덱스로 문서를 검색할 수 있습니다. `Constraint`를 하나씩 돌며 `executionPlan`을 만들고, 그에 따라 인덱스를 스캔해 조건에 맞는 문서를 모읍니다. 

대부분은 인덱스 스캔만으로 충분해서 테이블 풀 스캔이 필요 없습니다. 하지만 부분 인덱스를 쓰면 모든 문서가 인덱싱되어 있지 않을 수 있으므로 테이블 풀 스캔을 추가로 해야 합니다.

`Filter`를 더 똑똑하게 활용하면 부분 인덱스를 쓸 때도 테이블 풀 스캔을 피할 수 있습니다. 하지만 지금은 구현을 최대한 단순하게 유지하고 있고, 꼭 필요한 기능도 아니어서 생략했습니다.

```go
func (c *Collection) FindMany(_ context.Context, filter *database.Filter, opts ...*database.FindOptions) ([]*primitive.Map, error) {
	// ...

	fullScan := true

	var plan *executionPlan
	for _, constraint := range c.section.Constraints() {
		if plan = newExecutionPlan(constraint.Keys, filter); plan != nil {
			plan.key = constraint.Name
			fullScan = constraint.Partial != nil
			break
		}
	}

	scan := treemap.NewWith(comparator)
	appends := func(doc *primitive.Map) bool {
		if match == nil || match(doc) {
			scan.Put(doc.GetOr(keyID, nil), doc)
		}
		return len(sorts) > 0 || limit < 0 || scan.Size() < limit+skip
	}

	if plan != nil {
		sector, ok := c.section.Scan(plan.key, plan.min, plan.max)
		plan = plan.next

		for ok && plan != nil {
			sector, ok = sector.Scan(plan.key, plan.min, plan.max)
			plan = plan.next
		}

		if ok {
			sector.Range(appends)
		} else {
			fullScan = true
		}
	}

	if fullScan {
		c.section.Range(appends)
	}

	// ...
}
```

이렇게 만든 인덱스를 쓰면 인덱스를 쓰지 않을 때보다 200배 빠릅니다. 벤치마크에 쓴 `Collection`에는 문서 1000개가 저장되어 있습니다.

```go
BenchmarkCollection_FindOne/With_Index-4                  426932              3373 ns/op             416 B/op         15 allocs/op
BenchmarkCollection_FindOne/Without_Index-4                 1986            665737 ns/op           65168 B/op       5014 allocs/op
BenchmarkCollection_FindMany/With_Index-4                 377970              3690 ns/op             408 B/op         14 allocs/op
BenchmarkCollection_FindMany/Without_Index-4                2036            685697 ns/op           65068 B/op       5013 allocs/op
```

지금까지 작성한 코드의 최신 버전은 [memdb](https://github.com/siyul-park/uniflow/tree/main/pkg/database/memdb)에서 확인할 수 있습니다.

### 그 이후에

이렇게 만든 데이터베이스는 테스트와 개발 환경에서 쓰기에는 충분하지만, 아직 개선할 점이 몇 가지 있습니다.

지금의 인덱스는 `red-black tree` 기반이라 인덱스 풀 스캔과 인덱스 유니크 스캔만 지원한다는 한계가 있습니다. `b+ tree`를 도입해 더 다양한 스캔 방식을 지원하면 성능을 더 끌어올릴 수 있습니다.

실행 계획도 개선할 수 있습니다. 지금은 처음 만들어진 `executionPlan`을 그대로 쓰지만, 비용이 가장 적은 `executionPlan`을 고르도록 바꾸면 더 나은 실행 계획을 얻을 수 있습니다.

## 도움

- [ewlkkf](https://github.com/ewlkkf)
