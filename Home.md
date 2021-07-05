# 步骤如下:
1. 将sparkLineageImpl.scala 添加到工程中的任何一个位置
2. 实例化一个对象：
3. 调用对象中的commonRslt或者prettyRslt方法就可以获取到字段的字段端到端的关系图

# 测试样例一：
`val spark  = SparkSession.builder().master("local[*]").enableHiveSupport().getOrCreate()`

`spark.createDataFrame(Seq(("1","2","3"))).toDF("id","id2","id3").createOrReplaceTempView("uuu")`

`val df = spark.sql("select * from uuu")`

`val tx = new sparkLineageImplV1(spark)`

`print(tx.commRslt(df))`




# 测试样例二：

`val df2 = spark.createDataFrame(Seq(("1",92.1))).toDF("id","score")`

`val df3 = spark.createDataFrame(Seq(("1",92.3))).toDF("id","score")`

`df3.createOrReplaceTempView("tx")`

`df2.createOrReplaceTempView("tx2")`

`val df2 = spark.sql("""select * from (select * from tx union all select * from tx2) tmp""")`

`val tx2 = new sparkLineageImplV1(spark)`

`print(tx2.getRslt(df2))`
`print(tx2.prettyRslt(df2))`

# 结果如下：
`Map(id#12 -> List((_1#8,tx)), score#13 -> List((_2#9,tx)))`