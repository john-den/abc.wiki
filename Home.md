import org.apache.spark._
import org.apache.spark.sql._
import org.apache.spark.sql.Row
import org.apache.spark.sql.SQLContext
import org.apache.spark.sql.SparkSession

import com.mongodb.spark._
import com.mongodb.spark.MongoSpark
import com.mongodb.spark.config._
import com.mongodb.spark.config.ReadConfig
import com.mongodb.spark.config.WriteConfig
import com.mongodb.spark.sql._
import com.typesafe.config.ConfigFactory
import org.apache.spark.sql.functions._
import jodd.typeconverter.Convert
//import org.apache.hadoop.fs.FileSystem
//import org.apache.hadoop.fs.Path
import com.util.anthem._
//import org.apache.spark.SparkConf
//import org.apache.spark.sql.hive.HiveContext
import org.apache.hadoop.io.compress.CompressionCodec
import org.apache.hadoop.fs.{ FileSystem, FileUtil, Path }
import org.apache.hadoop.conf.Configuration
import org.apache.spark.sql.hive.HiveContext
import java.sql.Date
import org.apache.spark.sql.functions.countDistinct
import java.io.{ InputStream, InputStreamReader }
import java.beans.Encoder