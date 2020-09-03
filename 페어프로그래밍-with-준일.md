## 페어프로그래밍 with 준일

### event 의 해체 구문
Before
```javascript
$input.addEventListener('keydown', (event) => {
    if (event.key === 'Enter') {}
});
```

After 
```javascript
target.addEventListener('keydown', ({ key, target }) => {
    if (key === 'Enter') {
        this.props.onAdd(target.value);
    }
})
```

### 클래스 필드를 맨 위에 명시해 주기 
```javascript
class TodoApp {
    state;
    constructor () {
        this.state = {
            todoItem: [],
        }	        
    }
}
```

### 매개변수의 기본 값
```javascript
onAdd: (contents, completed = false) => {
    this.setState({
        todoItem: [
          ...this.state.todoItem,
            { completed, contents }
        ]
    });
}
```

### data-index
```javascript
this.target.innerHTML = items.map(({ contents, completed }, index) => `
    <li ${ getItemClass(completed, editingIndex === index) }>
        <div class="view" data-index=${index}>
          <input class="toggle" type="checkbox" ${ completed ? ' checked' : '' }/>
          <label class="label">${contents}</label>
          <button class="destroy"></button>
        </div>	      
    </li>`
)
```
```javascript
target.addEventListener('change', function (event) {
  if (event.target.classList.contains('toggle')) {
    const index = event.target.parentNode.dataset.index;
    props.toggle(index);
  }
})
```

### 이벤트 메서드 분리
```javascript
constructor(target, props = {}) {
    this.target = target;	    
    this.props = props;
    this.setEvent();
}
```
```javascript
setEvent () {
    this.target.addEventListener('change', ({ target }) => {
      if (target.classList.contains('toggle')) {
        const index = target.parentNode.dataset.index;
        this.props.toggle(index);
      }
    })

    this.target.addEventListener('click', ({ target }) => {
      if (target.classList.contains('destroy')) {
        const index = target.parentNode.dataset.index;
        this.props.remove(index);
      }
    })
}
```

### private 지정자
```javascript
export class TodoFilter {
    #target; #props;
    #setEvent () { 
        //... 
    }
}
```

### Debounce
```javascript
export const debounceFrameOf = callback => {
  let timer = null;
  return () => {
    clearTimeout(timer);
    timer = setTimeout(() => callback(), 1000 / 60);
  }
} 
```
```javascript
#setEvent () {
    this.#target.addEventListener('keydown', ({ key, target }) => {	    
    const target = this.#target;
    const debounceEnter = debounceFrameOf(() => {
      if (target.value.length === 0) return;
      this.#props.onAdd(target.value);
      target.value = '';
    });
    target.addEventListener('keydown', ({ key }) => {
      if (key === 'Enter') {	      
        debounceEnter();
      }
    })
}	  
```
