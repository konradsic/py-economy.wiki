# First steps with pyeconomy module
Congratulations! If you made it to here it means that you have the latest version of pyeconomy installed. Lets have a quick look how it works.
## Creating a basic Economy instance
To create a basic Economy instance create a Python file, for example `main.py`
```py
# Somewhere in the `main.py` file...
import pyeconomy as economy

economy_instance = pyeconomy.Economy(discord_mode=False)
```
Remember that you can name variables as you want, e.g. you can change `economy_instance` to `econ`, `instance`, `economy` etc. as far as it follows the Python syntax. 
Back to creating the instance we have now a Economy instance with `discord_mode` set to `False`, because in our first project we won't integrate Discord
## Checking for user's balance
To check for user's balance do the following:
```py
user = instance.get_user_by_id("1234567890")
balace = user.balance
# Remember that you can print what you want!
print(f"{user.name}'s balance: {user.wallet}$")
# Output: NoneType has no attribute 'wallet'
```
**But why an error?**

Here, you learned how to get user's balance, but no how to create an account. Visit the Feature Documentation for more help. **BUT** You learned how to get user's balance!

**What if this account existed?**
The output should be:
```
Example User's balance: 1234$
```
ExampleUser is the name of the account and 1234 is their balance
