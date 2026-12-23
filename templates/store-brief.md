# Store request template

Replace the three bracketed values and copy the following text into your connected assistant.

---

Help me request a private store in Initiate.

- Store name — [North Studio]
- Currency — [PKR]
- Brand — [Forest]

Check the available options using `initiate://stores/options` if supported. Ask me about missing or invalid details. Use the organization I authorize in Initiate.

Generate one fresh UUID for `idempotencyKey`. Call `initiate_create_store` with the four fields. Show me the proposed details and the returned `reviewUrl`. Wait for me to review the store in Initiate.

When I ask for the result, repeat the same tool call with all four values unchanged. Only report success if the status is `created` and a `storeId` is present. If the connection expires or the result is uncertain, ask me to check my dashboard before requesting another store.
