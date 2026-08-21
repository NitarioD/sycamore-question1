## Bugs I found and fixed

### 1. Unnecessary polling causing memory leak and performance degradation
- **Severity:** High
- **Who it hurts and how:** All users—the app becomes increasingly sluggish and unresponsive over time as the interval continues to fire API calls indefinitely. Each call consumes memory, network bandwidth, and CPU, leading to eventual tab/browser crashes and poor UX.
- **Cause:** The setInterval function that keeps running the loadLoans function is a bug that keeps the api call fire endlessly
- **My fix:** 
``` 
onMounted(() => {
  loadLoans()
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize) 
})
```
