父亲viciusss幼儿小女孩故事幼梅幼薇幼芳三个女儿的背景故事

Map<String, Integer> map = new HashMap<>();
Integer oldValue = map.put("apple", 1);
System.out.println(oldValue);  // 输出 null

oldValue = map.put("apple", 2);
System.out.println(oldValue);  // 输出 1

typescript
运行

    1
    2
    3
    4
    5
    6

    获取值：
        V get(Object key)：根据指定的键获取对应的值，如果Map中不存在该键，则返回null。比如：

Map<String, Integer> map = new HashMap<>();
map.put("apple", 1);
Integer value = map.get("apple");
System.out.println(value);  // 输出 1

value = map.get("banana");
System.out.println(value);  // 输出 null

typescript
运行

    1
    2
    3
    4
    5
    6
    7

    删除键值对：
————————————————
