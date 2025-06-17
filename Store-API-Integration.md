# 🎮 Construct 2 Store API Integration

This guide explains how to use the GameDistribution Store API in a Construct 2 project using the Execute JavaScript action.

---

## ✅ Prerequisites

1. Use the **"Execute JavaScript"** action in Construct 2 to interact with the Store API.  
   Example:
   
    ```javascript
    gdsdk.executeStoreAction({ action: 'ui.open' });
    ```

---

## 📦 Available Actions

| Description | JavaScript Code |
|------------|-----------------|
| Open Store UI | `gdsdk.executeStoreAction({ action: 'ui.open' });` |
| Close Store UI | `gdsdk.executeStoreAction({ action: 'ui.close' });` |
| Get Virtual Items | `await gdsdk.executeStoreAction({ action: 'api.items' });` |
| Buy a Product | `await gdsdk.executeStoreAction({ action: 'api.buyProduct', payload: { sku: 'ss-enhance-shield-5', quantity: 1 } });` |
| Inventory Items | `await gdsdk.executeStoreAction({ action: 'api.inventoryItems' });` |

More actions are available in the full documentation (see link below).

---

## 🧪 Example Game & Screenshot

- 🔗 [Download Example Construct 2 Game (.zip)](https://static.gamedistribution.com/developer/test-construct-2-game.zip)  
- 🖼️ Example UI:

  ![Store API Screenshot](https://static.gamedistribution.com/developer/store-api-usage.png)

---

## 📚 Full Store API Docs

➡️ [View the full HTML5 SDK Store API Documentation](https://github.com/GameDistribution/GD-HTML5/wiki/Store-API-Integration)

---