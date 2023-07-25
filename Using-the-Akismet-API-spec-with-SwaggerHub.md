To use an API schema file in SwaggerHub:

1. Create a free account at https://app.swaggerhub.com/signup?channel=direct.
2. Create a new blank API.
3. Paste the contents of `spec.yml` as your Swagger spec and save.
4. Click "Show UI Docs" on the left vertical bar and you should see something similar to the screenshot below.

<img width="1498" alt="swaggerhub" src="https://github.com/Automattic/akismet-api/assets/17325/cb210522-49d2-4ea7-b862-6a5668516cae">

Depending on if you set the "Auto Mock API" on or off when you created the API, you might see one or two servers available for you to use. Make sure you select the one that has `rest.akismet.com` in the domain as the other one is SwaggerHub's own mock server.

That's it! You can now execute any endpoints from the SwaggerHub documentation without having written a single line of code.


