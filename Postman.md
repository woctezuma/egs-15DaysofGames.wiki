### Cookie: `EGS_VAULT_UNLOCK`

1. Make sure you are connected to your [Epic Games][epic-games-store-login] account,
2. Visit [`epicgames.com/store/free-games`][epic-games-store-free-games],
3. Press `<Shift-F9>` in your web browser to access the storage section of the developer tools,
4. Use the filtering option to find the cookie value for `EGS_VAULT_UNLOCK`,

The cookie value includes the list of games offered during `15DaysofGames`, sorted in chronological order:
```json
{
    "a6f6c6bba62d4814bed688325715da36": true,
    "f305b45cd9f84130b141a4c5e460e4c4": true,
    "0fe852e624b04040baa3fe2744792e71": true,
    "a2181bfd7708461b8d7e35be01b34913": true,
    "25a288e54ed64c02b219baf3723dad82": true,
    "0001b164c0a34c95815ff03f5bce8297": true,
    "3835b295f61e4c5cb9e7408de513df9a": true,
    "5c99919c069841e19e2f93aa28546641": true,
    "4439d8927bde44848cc0cd9e5fa19cdd": true,
    "d048f02e0cae464b9acc6005750cc1bb": true,
    "9a04eb3ed8f04daf892cefd9fbe4aebc": true,
    "9c4df54d2e9f4e4bb59bea7e6a13895c": true,
    "2cbc0241b606499cb4608ef3711a4bb7": true,
    "f9975d73c4c0472c8a5f0601da47369b": true,
    "ce021049651345c9b0e2aa1f295f437f": true
}
```

For instance:
- `a6f6c6bba62d4814bed688325715da36` is the offer ID for [Shenmue III][egdata-shenmue-iii], offered on December 16, 2021,
- `ce021049651345c9b0e2aa1f295f437f` is the offer ID for the [Tomb Raider Trilogy][egdata-tomb-raider], offered on December 30, 2021.

<!-- Definitions -->

[epic-games-store-login]: <https://www.epicgames.com/login>
[epic-games-store-free-games]: <https://www.epicgames.com/store/free-games>
[egdata-shenmue-iii]: <https://database.egdata.app/offer/a6f6c6bba62d4814bed688325715da36>
[egdata-tomb-raider]: <https://database.egdata.app/offer/ce021049651345c9b0e2aa1f295f437f>