### Introduction
This page describes the advanced usage of the API.

### Details
**Paging**
All the lists returned by the Query APU or the Facade API are instances of PagedList? which exposes methods that help in pagination of the result. For Query API

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> StackOverflowApiQueryFactory queryFactory = StackOverflowApiQueryFactory.newInstance("appKey",StackExchangeSite.STACK_OVERFLOW);  
 QuestionApiQuery query = queryFactory.newQuestionApiQuery();  
 PagedList&lt;Question&gt; questions = query  
 .withSort(Question.SortOrder.HOT)  
 .withPaging(new Paging(1, 10))  
 .withTimePeriod(new TimePeriod(LAST_WEEK_DATE, CURRENT_DATE))  
 .withFilter("default")  
 .list();  
 while (questions.<b>hasMore()</b>) {  
  questions = query.withPaging(new Paging(questions.getPage() + 1, questions.getPageSize())).list();  
  // do something with questions  
 }  
</code></pre>
**[Throttle Limit](https://api.stackexchange.com/docs/throttle)**

Read the page about the API's Throttles and Quotas. From that page we can deduce:

* The maximum, burst, request rate is 30 requests per second, and this risks getting your app shut down.
* Your app will never be allowed more than 10,000 requests per day. This works out to 1 request every 9 seconds -- if the app runs 24 hours a day.
  Or,
  only 2 hours and 46 minutes of polling once per second.
 * Your application must monitor and respect the **[backoff flag](https://api.stackexchange.com/docs/wrapper)**.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;">  PagedList&lt;Question&gt; questions = queryFactory.newQuestionApiQuery()  
            .withPaging(paging).withFilter(filter)  
            .withSort(Question.SortOrder.MOST_HOT).withTags(tag)  
            .withFilter(filter).list();  
 int <b>timetoWait</b> = questions.getBackoff();  
</code></pre>

  Application must wait for  **timetoWait** seconds before making next request otherwise it will get error.
 
**API Providers**