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

### 2. Outstanding figure incorrectly included paid loans in total
- **Severity:** High
- **Who it hurts and how:** Users and stakeholders relying on accurate financial data—the dashboard displayed an inflated outstanding balance of ₦3,511,152.18 instead of the correct ₦3,500,435.94. This misrepresentation could lead to poor business decisions, inaccurate reporting, and loss of trust in the system.
- **Cause:** The computed property for totalOutstanding summed all loan amounts regardless of their status, including loans that had already been fully paid. Paid loans should have been excluded from the outstanding balance calculation.

- **My fix:** Added a conditional check to filter out loans with status "paid" before summing the total
``` 
const totalOutstanding = computed(() => {
  let total = 0
  for (const loan of loans.value) {
    if (loan.status !== "paid") {
      total += parseFloat(loan.amount_kobo) / 100
    }
  }
  return total.toFixed(2)
})
```
