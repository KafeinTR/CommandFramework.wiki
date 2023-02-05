**Register a command:**
```java
commandManager.registerCommand(command)
```
  
**Register a context:**
```java
`From JDA module:`
commandManager.registerContext(User.class, (sender, args, value, parameter) -> value.getAsUser());
commandManager.registerContext(Member.class, (sender, args, value, parameter) -> value.getAsMember());
commandManager.registerContext(Role.class, (sender, args, value, parameter) -> value.getAsRole());

`From Bukkit module.`
commandManager.registerContext(Player.class, (sender, args, value, parameter) -> {
    Player target = Bukkit.getServer().getPlayer(value);
    if (target == null) {
        sender.sendMessage("§cPlayer " + value + " not found.");
        return null;
    }

    return target;
});
```

**Register a completion:**
```java

`From JDA module:`
Completions is ignored for JDA right now.

`From Bukkit module:`
commandManager.registerCompletion(new Completion("@players") {
    @Override
    public List<String> getCompletions(@NotNull SenderComponent sender) {
       return Bukkit.getOnlinePlayers().stream()
        .map(HumanEntity::getName)
         .collect(Collectors.toList());
    }
});
```