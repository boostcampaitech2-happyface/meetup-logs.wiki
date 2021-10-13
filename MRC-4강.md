- 본인이 생각하는 핵심부문을 요약하기
- 의문점, 궁금했던 점도 적기
- 쓸만한 실습코드 있으면 여기다가 붙여넣기

### 영진
Improved Baseline은 Embedding Layer을 resize하지 않아도 되는 간편함이 있다.
```python
~~~~
```

### 재영

### 준홍

### 연주

### 현수
Improved Baseline은 Embedding Layer을 건드리지 않기 때문에, 기존에 있는 hidden features를 그대로 사용함으로서, initiialized된 special token을 활용하지 않는 장점이 있다.

### 세현

### 성욱
- Sparse Embedding -> TF-IDF 활용
- Sparse Embedding 특징
    - vector의 차원 = vocab_size
    - vocab이 커질수록 vector dim 커짐
    - n-gram term 활용할 때, n이 커지면 기하급수적으로 차원 증가
- 장점
    - 검색에 활용할 단어가 실제 문서에 들어가 있는지 없는지 볼 때 유용
- 단점
    - 의미(semantic)가 비슷하지만 다른 단어인 경우 비교가 불가능하다.
- **TF의 다양한 방법론**
    - Adjusted for doc length(TF)
    - binary
    - log normalization 등의 방식 존재
- BM25
    - **Heuristic하게 TF-IDF를 변경하여 사용해보기**