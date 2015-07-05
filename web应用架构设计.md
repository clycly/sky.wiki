## web应用架构设计图：
![](http://a2.qpic.cn/psb?/V11vwVKC2bpiQZ/BAz0XBeAMd*peWnlIESqGOFxee1r3XajumV9XRL4KdY!/b/dGABAAAAAAAA&bo=hgK4AQAAAAADBx8!&rf=viewer_4)

![]
(http://a1.qpic.cn/psb?/V11vwVKC2bpiQZ/.kIvYn2s5bV7Vy8vU8.zilAkRH8QAW.Bf3oAl*ALpXk!/b/dFQAAAAAAAAA&bo=fwJcAQAAAAADBwI!&rf=viewer_4)

### Memcached是一套分布式的高速缓存系统，由LiveJournal的Brad Fitzpatrick开发，但目前被许多网站使用以提升网站的访问速度，尤其对于一些大型的、需要频繁访问数据库的网站访问速度提升效果十分显著。
### 工作过程为：首先访问Memchched,Memcached无效则访问网络存储或数据库并且重新cache
![]
(http://a1.qpic.cn/psb?/V11vwVKC2bpiQZ/ytljpolR4WVS*tG3VzkxcxpPqwDdahdsKHTIcnocark!/b/dB4AAAAAAAAA&bo=bQI7AQAAAAADAHA!&rf=viewer_4)

### 数据库垂直分区
### 音乐网站，业务之间的关联关系并不紧密，可以把业务切割得足够独立，再把不同业务的数据放到不同的数据库服务器，而且万一其中一个业务崩溃了也不会影响其他业务的正常进行，并且也起到了负载分流的作用，大大提升了数据库的吞吐能力。
![]
(http://a1.qpic.cn/psb?/V11vwVKC2bpiQZ/DG7.W3uGE*D0BEBeGiZ8*nUZ16nexXuns1inhgkoYsE!/b/dB4AAAAAAAAA&bo=8wFWAQAAAAADAIA!&rf=viewer_4)