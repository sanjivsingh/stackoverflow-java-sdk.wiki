``### Introduction
This page describes the advanced usage of the API.

### Details
**Paging**
All the lists returned by the Query APU or the Facade API are instances of PagedList? which exposes methods that help in pagination of the result. For Query API

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> StackOverflowApiQueryFactory queryFactory = StackOverflowApiQueryFactory.newInstance("appKey");  
 QuestionApiQuery query = queryFactory.newQuestionApiQuery();  
 PagedList&lt;Question&gt; questions = query  
 .withSort(Question.SortOrder.HOT)  
 .withPaging(new Paging(1, 10))  
 .withTimePeriod(new TimePeriod(LAST_WEEK_DATE, CURRENT_DATE))  
 .withFetchOptions(EnumSet.of(FilterOption.INCLUDE_BODY, FilterOption.INCLUDE_COMMENTS))  
 .list();  
 while (questions.getTotal() &gt; (questions.getPageSize() * questions.getPage())) {  
  questions = query.withPaging(new Paging(questions.getPage() + 1, questions.getPageSize())).list();  
  // do something with questions  
 }  
</code></pre>
**Throttle Limit**
**API Providers**