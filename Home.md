开发目的：为了兼容不同客户需求 <br/>
连接池选择：选择druid <br/>
   :1：性能方面 hikariCP>druid>tomcat-jdbc>dbcp>c3p0 。hikariCP的高性能得益于最大限度的避免锁竞争。 <br/>
   :2：druid功能最为全面，sql拦截等功能，统计数据较为全面，具有良好的扩展性。 <br/>
   :3：综合性能，扩展性等方面，可考虑使用druid或者hikariCP连接池。 <br/>
   :4：可开启prepareStatement缓存，对性能会有大概20%的提升。 <br/>
实现思路：aop来获取标有注解TargetDataSource的方法，把需要的数据源设置到当前线程中。spring中AbstractRoutingDataSource的determineCurrentLookupKey方法能够返回数据源，重写该方法，获取当前线程中的数据源名称，动态设置当前数据源。
         