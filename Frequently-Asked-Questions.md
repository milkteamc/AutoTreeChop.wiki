## Where can I add VIP (or other) permissions?
Use a permission manager plugin such as [LuckPerms](https://luckperms.net/).  

## Does it support Folia?
Yes, it should work properly. If not, please create a GitHub issue.  
(A Folia-compatible version of LuckPerms can be download at [here](https://ci.lucko.me/job/LuckPerms-Folia/))  

## How can I enable/disable a feature?
Edit the `config.yml` file under `plugins/AutoTreeChop`.  

## AutoTreeChop doesn’t support my language!
Create a `<language code>.yml` file under `plugins/AutoTreeChop`.  
If possible, please also submit a pull request so other users can benefit from it. :)  

## Can AutoTreeChop prevent breaking player-made structures?
Unfortunately, we don’t have a fully reliable way to do this yet.  
However, you can try enabling the following options:  

```yml
# Stop chopping if the blocks are not connected (not part of the same tree)
stopChoppingIfNotConnected: false
# Stop chopping if the blocks are of different types
stopChoppingIfDifferentTypes: false
```

## More questions?

Join our [Matrix chat](https://matrix.to/#/#maoyue-dev:matrix.org) and ask in the AutoTreeChop support channel.