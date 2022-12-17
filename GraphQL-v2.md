# Additional tricks

These are additional tricks referenced in December 2022.

```
https://store.epicgames.com/graphql?operationName=getRelatedOfferIdsByCategory
&variables={"allowCountries":"FR","category":"","country":"FR","locale":"fr",
"namespace":"d5241c76f178492ea1540fce45616757","sortBy":"pcReleaseDate","sortDir":"DESC"}
&extensions={"persistedQuery":
{"version":1,"sha256Hash":"ff4dea7ebf14b25dc1cbedffe1d90620318a7bffea481fea02ac6e87310326f4"} }
```

or to get `lastModifiedDate` on top of the previous response:

```
https://www.epicgames.com/graphql?query={Catalog {catalogOffers() { elements { lastModifiedDate  id countriesBlacklist countriesWhitelist customAttributes {key value} isCodeRedemptionOnly prePurchase}paging {total}}}}
{
  Catalog {
    catalogOffers(
      namespace: "d5241c76f178492ea1540fce45616757",
      locale: "fr",
      params: {allowCountries:"FR", category:"", country:"FR", sortBy:"pcReleaseDate", sortDir:"DESC", codeRedemptionOnly: "*"}
    ) {
      elements {
        lastModifiedDate
        id
        countriesBlacklist
        countriesWhitelist
        customAttributes {
          key
          value
        }
        isCodeRedemptionOnly
        prePurchase
      }
      paging {
        total
      }
    }
  }
}
```