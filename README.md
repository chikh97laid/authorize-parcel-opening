# authorize-parcel-opening
Guepex API tip: how to authorize parcel opening (opening_decision)

# Guepex API Tips

## Allow the recipient to open the parcel

When creating a parcel with `POST /v1/parcels`, add the `opening_decision` field:

| Value    | Meaning |
|----------|---------|
| `accept` | Opening allowed. The label shows **OUVERTURE AUTORISEE** |
| `reject` | Opening not allowed |

### Example (Google Apps Script)

Add the field to your existing parcel object:

```javascript
const parcel = {
  // ...your other parcel fields
  opening_decision: "accept"
};
```

## Notes

- `accept` was successfully tested through the API on December 10, 2026.
- `reject` comes from the website form and has not been tested through the API.
- The field name was found in the "Ajouter un colis" form on the Guepex website.
- This is an unofficial tip, not affiliated with Guepex. Behavior may change.
- Never commit your API ID, token, or customer data.
