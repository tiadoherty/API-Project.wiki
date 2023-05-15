```js
store = {
  session: {
    // The currently logged in user. If no user is logged in, null
    user: {
      id: number,
      firstName: string,
      lastName: string,
      email: string,
      username: string
    }
  },
  spots: {
    // spots are stored by ID. 
    '1': {
      id: number,
      ownerId: number,
      address: string,
      city: string,
      state: string,
      country: string,
      lat: number,
      lng: number,
      name: string,
      description: text,
      price: number,
      createdAt: ISO-formatted Date,
      updatedAt: ISO-formatted Date,
      avgRating: number,
      previewImage: url,
      // When navigating to the edit spot page, additional spot information such as review data and spot images
      // are fetched and added to the store for a specific spot. 
      SpotImages: [
        {
          id: number,
          url: url,
          preview: boolean // true if this image should be the main or 'preview' image, false otherwise
        },
        {
          id: number,
          url: url,
          preview: boolean
        },
        // A spot may have many images, however, only the first 5 will be shown.
        ...
      ],
      Owner: {
        id: number,
        firstName: string,
        lastName: string
      },
      numReviews: number,
      avgStarRating: number,
      reviews: [
        {
          id: number,
          spotId: number,
          userId: number,
          review: string,
          stars: number, // number between 1 and 5
          createdAt: ISO-formatted date,
          updatedAt: ISO-formatted date,
          // Associated user for this review, i.e. who left the review
          User: {
            id: number,
            firstName: string,
            lastName: string
          },
          // Any associated images for this review
          ReviewImages: []
    },
    '2': {
      ...
    },
  },
};
```
