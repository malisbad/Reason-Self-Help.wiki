In order to update a state, you _must_ have a `self.send`, otherwise it won't update.

```
let balanceCallback = (self, (json, status)) => {
  let responseRecord = balanceResult(json);
  switch status {
  | 200 => self.ReasonReact.send(Loaded(responseRecord.data.balances))
  | _ => self.ReasonReact.send(LoadFailed)
  }
};
```
not
```
let balanceCallback = ((json, status)) => {
  let responseRecord = balanceResult(json);
  switch status {
  | 200 => Loaded(responseRecord.data.balances)
  | _ => LoadFailed
  }
};
```