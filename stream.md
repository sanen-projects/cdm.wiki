> stream应用于大数据量读取，ETL工具，防止内存溢出

## 示例

```
bootstrap.queryTable("user").stream(1000, rows->{
			System.out.println(rows);
		});
```
* int buffersize 缓存数据量
* Consumer<List<Map<String, Object>>> rows 提供一个消费者来消费数据


