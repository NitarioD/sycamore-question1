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

### 3. Modal expansion shows wrong loan after filtering due to index-based identification
- **Severity:** Medium
- **Who it hurts and how:** Users who apply search filters or sorting on the repayments table—clicking on a row opens the modal for the wrong loan because the expanded row is tracked by array index (i) rather than a unique identifier. As the filtered list (visibleLoans) changes, indices shift, causing confusion and potential data entry errors when users view or interact with the wrong loan details.
- **Cause:** The v-for directive used the loop index i as the :key and also stored it in expandedRow when a row was clicked. Since visibleLoans is a computed array that changes based on search filters, the index of any given loan changes when the list is filtered, sorted, or paginated. This creates a mismatch between the stored index and the actual loan the user intended to view.

- **My fix:** Replaced index-based identification with the loan's unique `id` property:

- *Before* `v-for="(loan, i) in visibleLoans" :key="i"` with `@click="expandedRow = i"`
- *After:* `v-for="loan in visibleLoans" :key="loan.id"` with `@click="expandedRow = loan.id"`
- Updated the modal template to find the loan by `id` instead of array index (`visibleLoans[expandedRow]` → lookup by `loan.id`)

```
<template v-for="loan in visibleLoans" :key="loan.id">
  <div v-if="expandedRow === loan.id">
    <h3>{{ loan.label }}</h3>
    <p>Status: {{ loan.status }}</p>
    <p>Due: {{ loan.schedule?.next_due }}</p>
    <p>Installment: {{ formatNaira(loan.installment_amount_kobo / 100) }}</p>
  </div>
</template>
```

### 4. Installment amount displayed incorrect value due to wrong field reference
- **Severity:** Medium
- **Who it hurts and how:** Users viewing loan details in the modal were seeing the NAN instead of the installment amount. 
- **Cause:** The modal template referenced loan.installment_amount_kobo for the installment amount instead of loan.amount_kobo. 

- **My fix:** Updated the field reference in the modal template to use the correct property:

```
<p>Installment: {{ formatNaira(loan.amount_kobo / 100) }}</p>
```