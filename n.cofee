# Shopping Cart with tax calculation
cart = [
  { name: "Mechanical Keyboard", price: 85, qty: 1 }
  { name: "USB-C Cable", price: 12, qty: 2 }
  { name: "Mouse Pad", price: 18, qty: 1 }
]

calculateTotal = (items, taxRate = 0.08) ->
  subtotal = 0
  subtotal += item.price * item.qty for item in items
  total = subtotal * (1 + taxRate)
  { subtotal, total: total.toFixed(2) }

summary = calculateTotal cart

console.log "=== Receipt ==="
console.log "#{item.qty}x #{item.name}: $#{item.price * item.qty}" for item in cart
console.log "Subtotal: $#{summary.subtotal}"
console.log "Total (with tax): $#{summary.total}"
