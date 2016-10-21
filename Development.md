## Backend
I have done, created full CRUD API is piece of cake. Easy. In this case i create `post` endpoint. The steps listed below.

1. Create a model file to `server/db/database_name/models/posts.js`
2. Create a controller file to `server/db/database_name/controllers/posts.js`
3. Make sure your controller present on `server/db/database_name/controllers/index.js`
4. The last is configure your endpoint path on `server/config/routes.js`
5. You done. To see the implementation, you can see [this commit](https://github.com/mitrais-cdc-js/reactGo/commit/1cea7a4e3c686ff1e863fdb41ff3e0f85f2737d3).

### Conclusion

* Learning Curve : 4 / 5 (Easy)
* Complexity : 4 / 5 (Simple)

## Frontend
Different with the backend, the frontend development is quite painful. As the sample frontend code from this framework not help much especially when add new module.

It is quite difficult to add new service like `post` in the frontend beside the default `topic`. It is caused by general action like `CREATE_REQUEST` and `REQUEST_SUCCESS`.
Some people mention [this issue](https://github.com/reactGo/reactGo/issues/527#issuecomment-248326291) too. 

Temporary Solution is modify `PreRenderMiddleware.js`, `client.jsx`, `server.jsx`, and another file. See [this commit](https://github.com/mitrais-cdc-js/reactGoReview/commit/5f83208b95a97b27b7988d8e4506633282d9ad41) to see the changes