> queryMap适用于直接对map，json对象的插入/修改



## 创建表
```
bootstrap.queryMap("tableName", map).setPrimary("id").create();
```

## 插入记录
```        
bootstrap.queryMap("tableName", map).insert();
```

## 批量插入(批量修改同理)
```        
bootstrap.queryMap("tableName", maps).insert();
```

## 主键删除
```
bootstrap.queryMap("tableName", map).setPrimary("id").delete();
```

## 主键修改
```
bootstrap.queryMap("tableName", map).setPrimary("id").update();
```

## 主键修改指定字段
```
bootstrap.queryMap("tableName", map).setPrimary("id").setFields("name").update();
```

## 条件修改
```
bootstrap.queryMap("tableName", map).setFields("name").update(C.eq("id", 1));
```