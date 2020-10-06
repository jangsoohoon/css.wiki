CSS에서 요소를 수직적으로 중앙에 정렬하는 좋은 방법이 없다는 것은 CSS 전체를 평가하는 데 있어서 큰 흠집이었습니다.

문제를 더 크게 만드는 것은 수직 중앙 정렬을 위한 테크닉들이 모호하고 직관적이지 않다는 것이었습니다. 오히려 명백한 코드(vertical-align:middle 같은)는 원할 때는 제대로 동작하지 않는 것처럼 보이는데 말이죠.

현재 수직 중앙 정렬을 위해 시도할 수 있는 것들은 margin을 음수 값으로 주는 것부터, display:table-cell 혹은 가상 요소(pseudo-element)에 꽉찬 높이를 주는 등 어처구니없는 핵(hack)들입니다. 때로는 이런 테크닉을 이용해 일을 마무리했겠지만, 이런 테크닉들은 어떤 상황에는 동작하지 않습니다. 만약 중앙으로 정렬하고 싶은 요소의 크기를 알지 못하고, 그 요소가 부모의 유일한 자식이 아닐경우 어떻게 해야할까요? 가상 요소를 사용해서 해결한 경우, 그 가상 요소를 다른 용도로 써야하는 경우에는 어떻게 해야할까요?

Flexbox와 함께라면 더 이상 걱정할 필요가 없습니다. 이제 어떤 것(수직이든 수평이든)이라도 align-items, align-self, 'justify-content’를 사용하면 힘들이지 않고 정렬할 수 있습니다.

```
.Aligner {
  display: flex;
  align-items: center;
  justify-content: center;
}

.Aligner-item {
  max-width: 50%;
}

.Aligner-item--top {
  align-self: flex-start;
}

.Aligner-item--bottom {
  align-self: flex-end;
}
```
FLEX 레이아웃 참고
https://joshuajangblog.wordpress.com/2016/09/19/learn-css-flexbox-in-3mins/

[ justify-content align-items](https://ipex.tistory.com/entry/CSS3-flex-Box-justifycontent-alignitems)