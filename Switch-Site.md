### Introduction

This page describes the API design to support different site.

### Details
One parameter can be used to swich to any site.

* stackoverflow
* serverfault
* superuser
* meta.stackoverflow
* etc

Use site "**stackoverflow**" 
<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> StackExchangeApiQueryFactory queryFactory = StackExchangeApiQueryFactory  
                     .newInstance("applicationKey", StackExchangeSite.STACK_OVERFLOW);  
</code></pre>

Use site "**serverfault**"
<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;">           StackExchangeApiQueryFactory queryFactory = StackExchangeApiQueryFactory  
                     .newInstance("applicationKey", StackExchangeSite.SERVER_FAULT);  
</code></pre>
For list of site supported, visit **StackExchangeSite**.
 