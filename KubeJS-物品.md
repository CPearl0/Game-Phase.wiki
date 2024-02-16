```java
// 为物品设置阶段限制。
void addItemRestriction(String phase, ItemStack ...item);

// 为模组内的所有物品设置阶段限制。
void addItemModRestriction(String phase, String ...mod);

// 为物品取消阶段限制。
void removeItemRestriction(String phase, ItemStack ...item);

// 为模组内的所有物品取消阶段限制。
void removeItemModRestriction(String phase, String ...mod);
```
