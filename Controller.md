### Transactions
```
DB::beginTransaction();
try {
  DB::commit();
} catch (\Exception $e) {
  DB::rollback();
  return $e->getMessage();
}
```

### Transaction compleja
```
DB::beginTransaction();
try {
  $payment = Payment::find($id_payment);
  $payment->id_status = 13;
  $payment->save();
  $card_payment = PaymentCard::find($payment->id_card_payment);
  $card_payment->id_status = 25;
  $card_payment->save();
  DB::commit();
} catch (\Exception $e) {
  DB::rollback();
  return $e->getMessage();
}
```