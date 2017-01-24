package com.test.mapreduce;
import java.io.IOException;
import java.util.StringTokenizer;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapred.jobdetailshistory_jsp;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WordCount {

	public  static Job job;
  public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable>{

    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();
    

    public void map(Object key, Text value, Context context
                    ) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) {
        word.set(itr.nextToken());
        jobStatus();
        context.write(word, one);
        
       
      }
    }
  }

  public static class IntSumReducer
       extends Reducer<Text,IntWritable,Text,IntWritable> {
    private IntWritable result = new IntWritable();

    public void reduce(Text key, Iterable<IntWritable> values,
                       Context context
                       ) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable val : values) {
        sum += val.get();
      }
      result.set(sum);
      System.out.println("\n \n \n \n");
      System.out.println(context.getStatus());
      context.write(key, result);
      
    }
  }
  
  public static void jobStatus() throws IOException
  {
	  System.out.println("\n \n \n \n Inside job Status");
	  System.out.println(job.getTrackingURL());
	  System.out.println(job.mapProgress());
  }

  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();
    job = Job.getInstance(conf, "word count");
    
    job.setJarByClass(WordCount.class);
    job.setMapperClass(TokenizerMapper.class);
    job.setCombinerClass(IntSumReducer.class);
    job.setReducerClass(IntSumReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(IntWritable.class);
   
    
    //Here you get the requested info
    System.out.println("/n /n /n /n");
    System.out.println(job.getJobID());
    System.out.println(job.getJobName());
    System.out.println(job.getUser());
    System.out.println(job.getWorkingDirectory());

    
    //and you get the required information as you want using job variable.Check it.
    
    
    
    FileInputFormat.addInputPath(job, new Path(args[0]));
    
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    
    System.exit(job.waitForCompletion(true) ? 0 : 1);
    System.out.println("\n \n \n \n iiiiiiiii");
   
    System.out.println(job.getTrackingURL());
   
  }
}