```java
// 使玩家拥有阶段
void addPhase(ServerPlayer player, String phase);

// 使玩家失去阶段
void removePhase(ServerPlayer player, String phase);

// 使玩家失去所有阶段
void clearPhase(ServerPlayer player);

// 测试玩家是否拥有某阶段
boolean hasPhase(ServerPlayer player, String phase);
```
