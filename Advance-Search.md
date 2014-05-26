### Introduction

This page describes the advanced Search method available with Stack Exchange API V2.x.

### Details

Following example describes about advance search feature of stack exchange API.

API does provide filtering/selecting questions based of following parameter
* User Ids
* Tagged with
* Not tagged with
* Title
* Query String
* closed
* Migrated
* wiki
* notice
* accepted
* min views
* max answers


<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;">           StackExchangeApiQueryFactory queryFactory = StackExchangeApiQueryFactory  
                     .newInstance("applicationKey",  
                               StackExchangeSite.STACK_OVERFLOW);  
           Paging paging = new Paging(1, 100);  
           int minViews = 100;  
           int minAnswers = 10;  
           String filterName = "default";  
           String query = "mongodb";  
           List&lt;String&gt; tagged = new ArrayList&lt;String&gt;();  
           tagged.add("java");  
           tagged.add("mongodb");  
           List&lt;String&gt; nottagged = new ArrayList&lt;String&gt;();  
           nottagged.add("php");  
           PagedList&lt;Question&gt; questions = queryFactory  
                     .newAdvanceSearchApiQuery().withMinViews(100)  
                     .withAccepted(true).withClosed(true).withMigrated(true)  
                     .withMinViews(minViews).withMinAnswers(minAnswers)  
                     .withNotice(true).withFilter(filterName).withQuery(query)  
                     .withTags(tagged).withOutTags(nottagged).list();  
</code></pre>

With Advance Search query method , you can try any conbination of parameter for your selection.