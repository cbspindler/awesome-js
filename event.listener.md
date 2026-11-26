```javascript
const controller = new AbortController();
const { signal } = controller;

document.addEventListener('surprise', () => console.log('SURPRISE!'), { signal });

document.dispatchEvent(new Event('surprise')); // SURPRISE!

controller.abort();

document.dispatchEvent(new Event('surprise')); // true
```