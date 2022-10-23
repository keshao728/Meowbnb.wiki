```js
store = {
  spots: {
    allSpots: {},
    singleSpot: {},
},


  reviews: {
    // When on a single spot, use the spot slice.
    spot: {},
    // When on the user's reviews, use the user slice.
    user: {},
    },
};
```