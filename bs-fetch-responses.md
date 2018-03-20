bs-fetch doesn't intuitively let you handle more than just once aspect of the request response.
Below are patterns to use to get around that.

```
let get = (url, callback, handleError) => {
  Js.Promise.(
    Fetch.fetch(url)
    |> then_(response => {
      let status = Fetch.Response.status(response);
      Js.log(status);
      Fetch.Response.json(response) |> resolve;
    })
    |> then_((value) => callback(value) |> resolve)
    |> catch(err => handleError(err) |> resolve)
    |> ignore
  );
};
```
A function can consume the above as shown below:

```
let test = () => {
  Requests.get(
    "http://demo5407715.mockable.io/market-data",
    (response) => Js.log(response),
    (err) => Js.log(err)
  );
};
```