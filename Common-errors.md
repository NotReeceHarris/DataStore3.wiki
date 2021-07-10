# SQL code
When coding your SQL you will get to the point you need to concatenate variables inside your SQL code, there are some common errors that happen.
## Not adding parentheses.
SQL needs parentheses around values Not column names but the values going into the column for example say I want to add some gold to someones account I would do this
```lua
local payload = "UPDATE userData SET gold ='"..goldValue.."' WHERE userId = '"..player.UserId.."';"
local response = DataStore3.PostPayload(url, apiKey, username, payload)
```
```python
gold ='"..goldValue.."' # See how I put ' before " and after the concatenate I put ' after "
                        # for example say goldValue was 10 when you send the request to the server the SQL execute will now see this...
```
✔️
```sql
UPDATE userData SET gold ='10' WHERE userId = '2685277144';
```

***

```python
gold ="..goldValue.." # But if I didn't add ' before " and add ' after " the SQL would see this and through an error
```
❌
```sql
UPDATE userData SET gold = 10 WHERE userId = 2685277144;
```