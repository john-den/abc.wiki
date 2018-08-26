package com.org.abc

import org.apache.spark._ import org.apache.spark.sql._ import org.apache.spark.sql.Row import org.apache.spark.sql.SQLContext import org.apache.spark.sql.SparkSession

import com.mongodb.spark._ import com.mongodb.spark.MongoSpark import com.mongodb.spark.config._ import com.mongodb.spark.config.ReadConfig import com.mongodb.spark.config.WriteConfig import com.mongodb.spark.sql._ import com.typesafe.config.ConfigFactory import org.apache.spark.sql.functions._ import jodd.typeconverter.Convert import org.apache.hadoop.fs.FileSystem import org.apache.hadoop.fs.Path import com.util.abc._ import org.apache.spark.SparkConf //import org.apache.spark.sql.hive.HiveContext import org.apache.hadoop.io.compress.CompressionCodec import org.apache.hadoop.fs.{ FileSystem, FileUtil, Path } import org.apache.hadoop.conf.Configuration import org.apache.spark.sql.hive.HiveContext import java.sql.Date import org.apache.spark.sql.functions.countDistinct //import scala.collection.generic.BitOperations.Long

/**

@author 
@version 1.0
Hive to Mongo Ingestion Process class */
object HiveToMongo { def main(args: Array[String]): Unit = {

val spark: SparkSession = getSparkContext()
val sqlcontext = spark.sqlContext
val sparkContext = spark.sparkContext

val currentloadTime = DateUtil.getCurrentDate("yyyyMMdd")

val mongoSqlContext = SQLContext.getOrCreate(sparkContext)
import mongoSqlContext.implicits._

val hostUrl = ConfigFactory.load().getString("host_url")
println(" printing hostUrl " + hostUrl)

val database = ConfigFactory.load().getString("database")
println(" printing database value " + database)

val auditTablename = ConfigFactory.load().getString("hive.member.db.audit.table")

val job_configuration = ConfigFactory.load().getString("job_config")
println(" printing job_configuration value " + job_configuration)

val load_start_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

val readConfig = ReadConfig(Map("uri" -> hostUrl, "database" -> database, "collection" -> job_configuration))

// val readConfig = ReadConfig(Map("uri" -> "mongodb://srcdpdsrw:%40nthemDPdsrw@va33dlvmdb001.wellpoint.com:37043/PDS?authSource=PDS", "database" -> "PDS", "collection" -> "spark_job_config"))

var customRdd = MongoSpark.load(sparkContext, readConfig)
println(" printing customRdd value " + customRdd)

val jobName = if (args.length > 0) args(0) else "member_details"
println("Job Name::" + jobName)

var filteredRdd = customRdd.filter(doc => doc.getString("job_name") == jobName)
println("printing filteredRdd value " + filteredRdd)
println(filteredRdd.count)

println("hive_query::" + filteredRdd.first.getString("hive_query"))
println("collection_name::" + filteredRdd.first.getString("collection_name"))

var sourceCollection = filteredRdd.first.getString("collection_name")
println("sourceCollection:" + sourceCollection)

var maxDtQuery = filteredRdd.first.getString("hive_maxquery")
println(" printing maxDtQuery value " + maxDtQuery)

var Sourcetablename = maxDtQuery.split("""\ """).last
//Sourcetablename = Sourcetablename.split(""".""").last
println(" printing Sourcetablename value " + Sourcetablename)

var maxloadDt = sqlcontext.sql(maxDtQuery)
println(" printing maxloadDt value " + maxloadDt)

var maxLoadIngestionDt: String = maxloadDt.first().getString(0)
println(" printing max LoadIngestionDt value " + maxLoadIngestionDt)

if (args.length > 1 && args(1).equals("hist")) {
  var secondArgmt: String = args(1)
  println(" printing secondArgmt value::" + secondArgmt)

  //var histquery = filteredRdd.first.getString("hive_histquery")
  //println(" printing queries value " + histquery)
  
  var histquery = filteredRdd.first.getString("hive_query")
  println(" printing queries value " + histquery)
  
  //var finalhistquery = histquery.concat(") tbl1 where tbl1.rnum = 1")
  var finalhistquery = histquery.concat(") tbl1 where tbl1.rnum = 1 and tbl1.loadingstnid is not null")
// histquery = sqlcontext.sql(histquery.concat(") tbl1 where tbl1.rnum = 1"))

  var partitionDF = sqlcontext.sql(finalhistquery)
  
  
  //println(" printing partitionDF value " + partitionDF.show())
  
  //  var partitionDF = sqlcontext.sql(queries.concat(" LIMIT 30"))
// var partitionDF = sqlcontext.sql(histquery) // partitionDF = partitionDF.orderBy(col("loadDtm").desc) println(" printing partitionDF value " + partitionDF.show(5))

  var hiveCount: Int = partitionDF.count().intValue()
  //      var hiveCount: Int = partitionDF.agg(countDistinct("_id")).
  println(" printing hiveCount value " + hiveCount)

  var collectionName = filteredRdd.first.getString("collection_name")
  var db = filteredRdd.first.getString("database")

  println("mongo collection::" + collectionName)
  println("mongo database::" + db)

  if (!collectionName.isEmpty()) {
    val writeConfig = WriteConfig(Map(
      "uri" -> hostUrl,
      "database" -> db, "collection" -> collectionName))
    MongoSpark.save(partitionDF, writeConfig)
  } else {
    println("Collection is empty")
  }

  var readaudit = ReadConfig(Map("uri" -> hostUrl, "database" -> db, "collection" -> collectionName))
  var mongoDF = mongoSqlContext.loadFromMongoDB(readaudit)
  println("printing the dataframe read " + mongoDF.show(10))

  //var mongoDF = dfAudit.filter($"loadingstnid".contains(loadIngestionDt))
  // println("printing the mongo dataframe " + mongoDF)

  var mongoCount: Int = mongoDF.count().intValue()
  println("printing the mongo count " + mongoCount)

  var hiveMongoDiff: Long = hiveCount - mongoCount
  println("printing hiveMongoDiff value " + hiveMongoDiff)

  if (hiveMongoDiff > 0) {

    // var inputDF = partitionDF.as("hive").join(mongoDF.as("mongofeed"), $"hive._id" === $"mongofeed._id", "inner").select("hive.*")
    //var rjctrecordsDF = partitionDF.except(inputDF).repartition(10)
    //var rjctrecordsDF = partitionDF.sort("_id").except(mongoDF.sort("_id")).repartition(1)

    var partitionDFKey = partitionDF.select($"_id")
    
    println(" printing partitionDFKey " + partitionDFKey.show(10))
    
    var mongoDFDFKey = mongoDF.select($"_id")
    
    println(" printing mongoDFDFKey " + mongoDFDFKey.show(10))

    var rjctrecordsDF = partitionDFKey.except(mongoDFDFKey)
    
     rjctrecordsDF = rjctrecordsDF.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloadTime))
// println(" printing rejectedrecords " + rjctrecordsDF.show()) //
// var staleMongoDF = mongoDFDFKey.except(partitionDFKey)

    // var rjctrecordsDF = partitionDF.except(inputDF).repartition(1)
    println(" printing rejectedrecords " + rjctrecordsDF.show())
    // rjctrecordsDF = rjctrecordsDF.drop(rjctrecordsDF.col("_id"))
    rjctrecordsDF = rjctrecordsDF.repartition(1)
// println(" printing stale mongo df " + staleMongoDF.show()) //
// staleMongoDF = staleMongoDF.limit(10)

// println(" printing stale staleMongoDF " + staleMongoDF.show())

    val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
    var rejectTable = Sourcetablename.concat("_rjct")

    sqlcontext.setConf("hive.exec.dynamic.partition", "true")
    sqlcontext.setConf("hive.exec.dynamic.partition.mode", "nonstrict")
    rjctrecordsDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)
//
// staleMongoDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)

    var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
    var load_id = maxloadID.first().getString(0)
    println(" printing load_id value " + load_id)

    //    val a = if (i == 1) x else y
    var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
    println("printing maxLoadid1 step1 value " + maxLoadid1)
    maxLoadid1 = maxLoadid1 + 1
    println("printing maxLoadid1 step2 value " + maxLoadid1)
    var maxLoadid2 = maxLoadid1
    println("printing maxLoadid value " + maxLoadid2)

    val jobname: String = "hive2mongo"
    var jobsts: String = "Unprocessed Records"
    val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
// sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + mongoCount + "','" + hiveMongoDiff + "','" + jobsts + "'") sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")

  }
  else
  {
    val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
    var maxloadID = sqlcontext.sql(" select max(btch_load_id) from " + auditTable)
    var load_id = maxloadID.first().getString(0)
    println(" printing load_id value " + load_id)

    //    val a = if (i == 1) x else y
    var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
    println("printing maxLoadid1 step1 value " + maxLoadid1)
    maxLoadid1 = maxLoadid1 + 1
    println("printing maxLoadid1 step2 value " + maxLoadid1)
    var maxLoadid2 = maxLoadid1
    println("printing maxLoadid value " + maxLoadid2)
    
    val jobname: String = "hive2mongo"
    var jobsts: String = "Processed Records"
    val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
    sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")

  }
} else {

  val loadIngestionDt = if (args.length > 1) args(1) else maxLoadIngestionDt
  println(" printing loadIngestionDt value::" + loadIngestionDt)

  var queries = filteredRdd.first.getString("hive_query")
  println(" printing queries value " + queries)

  //      var queries = filteredRdd.first.getString("hive_query")
  //      println(" printing queries value " + queries)

  //  var subQuery = filteredRdd.first.getString("hive_subquery")
  //  println(" printing queries value " + subQuery)

 // var finalQuery = queries.concat("'").concat(loadIngestionDt).concat("')").concat(subQuery).concat("'").concat(loadIngestionDt).concat("'")

//  val partitionDF = sqlcontext.sql(queries.concat(" and load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))
  
  
  val partitionDF = sqlcontext.sql(queries.concat(" where load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("') tbl1 where tbl1.rnum = 1 and tbl1.loadingstnid is not null"))
  println(" printing partitionDF value " + partitionDF.show())
  
  //println(" printing queries value " + finalQuery)

  // val partitionDF = sqlcontext.sql(queries.concat(" where load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("' LIMIT 20"))
  //      val partitionDF = sqlcontext.sql(queries.concat(" and load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))
  //      var partitionDF = sqlcontext.sql(queries.concat(" and tbl1.load_ingstn_id=").concat("'").concat(loadIngestionDt).concat("'"))

  //var partitionDF = sqlcontext.sql(finalQuery)

  
  
 // println(" printing partitionDF value " + partitionDF.show())

  var hiveCount: Int = partitionDF.count().intValue()
  //var hiveCount: Int = partitionDF.agg(countDistinct("_id")).toString().toInt
  //var hiveCount: Long = partitionDF.agg(countDistinct("_id")).toString().toLong
  println(" printing hiveCount value " + hiveCount)

  val collectionName = filteredRdd.first.getString("collection_name")
  val db = filteredRdd.first.getString("database")
  if (!collectionName.isEmpty()) {
    val writeConfig = WriteConfig(Map(
      "uri" -> hostUrl,
      "database" -> db, "collection" -> collectionName))
    MongoSpark.save(partitionDF, writeConfig)
  } else {
    println("Collection is empty")
  }

  println("mongo collection::" + collectionName)
 println("mongo database::" + db)

  val readaudit = ReadConfig(Map("uri" -> hostUrl, "database" -> db, "collection" -> collectionName))

  var dfAudit = mongoSqlContext.loadFromMongoDB(readaudit)

  println("printing the dataframe read " + dfAudit.show(10))

  var mongoDF = dfAudit.filter($"loadingstnid".contains(loadIngestionDt))
  println("printing the mongo dataframe " + mongoDF)

  var mongoCount: Int = dfAudit.filter($"loadingstnid".contains(loadIngestionDt)).count().intValue()
  // var mongoCount: Long = dfAudit.filter($"loadingstnid".contains(loadIngestionDt)).count().longValue()
  println("printing the mongo count " + mongoCount)

  var hiveMongoDiff: Int = hiveCount - mongoCount
  println("printing hiveMongoDiff value " + hiveMongoDiff)

  if (hiveMongoDiff > 0) {

    // var inputDF = partitionDF.as("hive").join(mongoDF.as("mongofeed"), $"hive._id" === $"mongofeed._id", "inner").select("hive.*")

    var partitionDFKey = partitionDF.select($"_id")
    var inputDFKey = mongoDF.select($"_id")

    var rjctrecordsDF = partitionDFKey.except(inputDFKey)
    // var rjctrecordsDF = partitionDF.sort("_id").except(mongoDF.sort("_id")).repartition(1)
    //var rjctrecordsDF = partitionDF.except(inputDF).repartition(1)
    
    rjctrecordsDF = rjctrecordsDF.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloadTime))

    println(" printing rejectedrecords " + rjctrecordsDF.show())
// var rjctrecordsDF1 = inputDFKey.except(partitionDFKey) //
// rjctrecordsDF1 = rjctrecordsDF1.withColumn("load_ingstn_id", lit(maxLoadIngestionDt)).withColumn("load_dt", lit(currentloadTime)) //
// println(" printing rejectedrecords " + rjctrecordsDF1.show())

    //        rjctrecordsDF = rjctrecordsDF.drop(rjctrecordsDF.col("_id"))

    rjctrecordsDF = rjctrecordsDF.repartition(1)

    val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
    var rejectTable = Sourcetablename.concat("_rjct")

    sqlcontext.setConf("spark.sql.parquet.compression.codec", "snappy")
    sqlcontext.setConf("hive.exec.dynamic.partition", "true")
    sqlcontext.setConf("hive.exec.dynamic.partition.mode", "nonstrict")
    rjctrecordsDF.write.mode(SaveMode.Overwrite).insertInto(rejectTable)
// rjctrecordsDF1.write.mode(SaveMode.Overwrite).insertInto(rejectTable)

    var maxloadID = sqlcontext.sql("select max(btch_load_id) from " + auditTable)
    var load_id = maxloadID.first().getString(0)
    println(" printing load_id value " + load_id)

    //    val a = if (i == 1) x else y
    var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
    println("printing maxLoadid1 step1 value " + maxLoadid1)

    maxLoadid1 = maxLoadid1 + 1
    println("printing maxLoadid1 step2 value " + maxLoadid1)
    var maxLoadid2 = maxLoadid1
    println("printing maxLoadid value " + maxLoadid2)

    val jobname: String = "hive2mongo"
    var jobsts: String = "Unprocessed Records"
    val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")

 //   sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + mongoCount + "','" + hiveMongoDiff + "','" + jobsts + "'")
          sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'")
  } else {

    val auditTable = ConfigFactory.load().getString("hive.member.db.audit.table")
    var loadIDDF = sqlcontext.sql("select max(btch_load_id) from " + auditTable)
    var load_id = loadIDDF.first().getString(0)
    println(" printing load_id value " + load_id)

    //    val a = if (i == 1) x else y
    var maxLoadid1: Int = if (load_id == null || load_id == "") 1 else load_id.toInt
    println("printing maxLoadid1 step1 value " + maxLoadid1)
    maxLoadid1 = maxLoadid1 + 1
    println("printing maxLoadid1 step2 value " + maxLoadid1)

    var maxLoadid2 = maxLoadid1
    println("printing maxLoadid2 value " + maxLoadid2)

    val jobname: String = "hive2mongo"
    var jobsts: String = "Processed Records"
    val load_end_dtm = DateUtil.getCurrentDate("yyyy-MM-dd HH:mm:ss")
// sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "','" + hiveCount + "','" + mongoCount + "','" + hiveMongoDiff + "','" + jobsts + "'") sqlcontext.sql("INSERT INTO " + auditTable + " SELECT '" + maxLoadid2 + "','" + jobname + "','" + Sourcetablename + "','" + db.concat(".") concat (collectionName) + "','" + load_start_dtm + "','" + load_end_dtm + "', ' " + hiveCount + " ' , ' " + mongoCount + " ' , ' " + hiveMongoDiff + " ' ,'" + jobsts + "'") }

}
} def getSparkContext(): SparkSession = { val hostUrl = ConfigFactory.load().getString("host_url") println(" printing hostUrl " + hostUrl)

val hiveMetastore = ConfigFactory.load().getString("hive_metastore_url")
println(" printing hiveMetastore " + hiveMetastore)
val spark = SparkSession.builder().enableHiveSupport()
  .master("yarn")
  //  .master("local")
  .appName("MongoSparkConnector")
  .config("spark.mongodb.input.uri", hostUrl)
  .config("spark.mongodb.output.uri", hostUrl)
  .config("hive.metastore.uris", hiveMetastore)
  .getOrCreate()
spark
}

object ReadHive { val sparkContext: SparkContext = new SparkContext() }

def getHadoopConfiguration: Configuration = { ReadHive.sparkContext.hadoopConfiguration }

}


===========================================
package com.util.abc

import org.joda.time.DateTime;
import org.joda.time.format.DateTimeFormat;
import org.joda.time.format.DateTimeFormatter;

/**
 * Utility class for Date
 */

object DateUtil {

  /**
   * Returns the current data in the requested Date format
   */
  def getCurrentDate(format: String): String = {
    DateTimeFormat.forPattern(format).print(new DateTime());
  }

  def getPriorDateLookingBack(format: String, lookbackMonths: Int): String = {
    DateTimeFormat.forPattern(format).print(new DateTime().minusMonths(lookbackMonths));
  }

  def getHourOfDay(): Int = {
    new DateTime().hourOfDay().get
  }

}
========================================================================



pom.xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>abc</groupId>
	<artifactId>HiveToMongo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>HiveToMongo</name>
	<build>
		<sourceDirectory>src/main/scala</sourceDirectory>
		<testSourceDirectory>src/test/scala</testSourceDirectory>

		<plugins>
			<!-- mixed scala/java compile -->
			<plugin>
				<groupId>net.alchim31.maven</groupId>
				<artifactId>scala-maven-plugin</artifactId>
				<version>3.2.2</version>
				<executions>
					<execution>
						<id>compile</id>
						<goals>
							<goal>compile</goal>
						</goals>
						<phase>compile</phase>
					</execution>
					<execution>
						<id>test-compile</id>
						<goals>
							<goal>testCompile</goal>
						</goals>
						<phase>test-compile</phase>
					</execution>
					<execution>
						<phase>process-resources</phase>
						<goals>
							<goal>compile</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
			<!-- for fatjar -->
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-assembly-plugin</artifactId>
				<version>3.1.0</version>
				<configuration>
					<descriptorRefs>
						<descriptorRef>jar-with-dependencies</descriptorRef>
					</descriptorRefs>
					<finalName>HiveToMongo-0.0.1-SNAPSHOT</finalName>
					<appendAssemblyId>false</appendAssemblyId>
				</configuration>
				<executions>
					<execution>
						<id>assemble-all</id>
						<phase>package</phase>
						<goals>
							<goal>single</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-jar-plugin</artifactId>
				<configuration>
					<archive>
						<manifest>
							<addClasspath>true</addClasspath>
							<mainClass>fully.qualified.MainClass</mainClass>
						</manifest>
					</archive>
				</configuration>
			</plugin>
		</plugins>
	</build>
	<dependencies>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-core_2.11</artifactId>
			<version>2.3.0</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-sql_2.11</artifactId>
			<version>2.3.0</version>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.mongodb.spark</groupId>
			<artifactId>mongo-spark-connector_2.11</artifactId>
			<version>2.2.1</version>
		</dependency>
		<dependency>
			<groupId>org.apache.spark</groupId>
			<artifactId>spark-hive_2.11</artifactId>
			<version>2.3.0</version>
		</dependency>
		<dependency>
			<groupId>com.typesafe</groupId>
			<artifactId>config</artifactId>
			<version>1.3.3</version>
		</dependency>
	</dependencies>
</project>
