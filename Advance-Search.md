Introduction

Add your content here.

Details

Add your content here. Format your content with:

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