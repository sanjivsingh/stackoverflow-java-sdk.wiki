### Introduction

The Query API provides a Builder like syntax to the StackOverflow? API. This page gives a few examples of usage of this API.


### Details
To use the Query API one has to create the appropriate Query object using StackOverflowApiQueryFactory? and populate it with parameters.

For example to get the hot questions:

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> StackOverflowApiQueryFactory queryFactory = 
StackOverflowApiQueryFactory.newInstance("appKey", StackExchangeSite.STACK_OVERFLOW);  
 List&lt;Question&gt; questions = queryFactory.newQuestionApiQuery()  
 .withSort(Question.SortOrder.LEAST_HOT)  
 .withPaging(new Paging(1, 10))  
 .withTimePeriod(new TimePeriod(LAST_WEEK_DATE, CURRENT_DATE))  
 .withFilter("myFilter")  
 .list();  
</code></pre>

There are other custom methods available like syntax to the StackOverflow API methode?

* listUnAnsweredQuestions();
* listUnAnsweredQuestionsByUser();
* listUnAcceptedQuestionsByUser();
* listQuestionsWithNoAnswerByUser();
* listTopQuestionsWithTagPostedByUser();
* listUserFeaturedQuestions();
* listFeaturedQuestions();
* listUnansweredUserQuestionWithFavoriteTags();
* listMyFavoritesQuestions();
* listMyQuestions();
* listMyQuestionsWithNoAnswer();
* listMyUnacceptedQuestions();
* listMyUnansweredQuestions();
* listMyFeaturedQuestions();
* listMyTopQuestionsWithTag();
* listQuestionsWithNoAnswer();
* listFrequentlyAskedQuestionsByTags();

Similarly to get a list of users sorted by name:

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> StackOverflowApiQueryFactory queryFactory = StackOverflowApiQueryFactory.newInstance("appKey",StackExchangeSite.STACK_OVERFLOW);  
 List&lt;User&gt; users = queryFactory.newUserApiQuery()  
 .withSort(User.SortOrder.NAME_ASCENDING)  
 .list();  
</code></pre>
There are similar Query interfaces for Answers, Comments, Timelines, Badges etc. For a complete list of all available Query interfaces look at the methods of the class StackOverflowApiQueryFactory?. Note that to use the API without the key you will have to create the StackOverflowApiQueryFactory? with null application key.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> StackOverflowApiQueryFactory queryFactory = StackOverflowApiQueryFactory.newInstance(null,StackExchangeSite.STACK_OVERFLOW);  
</code></pre>