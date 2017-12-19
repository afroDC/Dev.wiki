While doing testing:

Everything was working fine until suddently my RPT token became invalid. My response code is error 500.

```
2017-12-19 17:31:20,397 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:121) -  Searching users from LDAP
2017-12-19 17:31:20,398 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:149) - ----------
2017-12-19 17:31:20,398 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:150) -  ### RAW PARAMS ###
2017-12-19 17:31:20,398 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:151) -  filter string =
2017-12-19 17:31:20,398 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:152) -  startIndex = 1
2017-12-19 17:31:20,398 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:153) -  count = 200
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:154) -  sortBy =
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:155) -  sortOrder =
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:156) -  attributes = null
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:266) -  ### CONVERTED PARAMS ###
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:267) -  parsed filter = inum=*
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:268) -  startIndex = 1
2017-12-19 17:31:20,399 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:269) -  count = 200
2017-12-19 17:31:20,400 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:270) -  sortBy = displayName
2017-12-19 17:31:20,400 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:271) -  sortOrder = ascending
2017-12-19 17:31:20,400 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:272) -  attributes = null
2017-12-19 17:31:20,401 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:277) -  ### RESULTS INFO ###
2017-12-19 17:31:20,401 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:278) -  totalResults = 2
2017-12-19 17:31:20,402 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:279) -  itemsPerPage = 2
2017-12-19 17:31:20,402 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:280) -  startIndex = 1
2017-12-19 17:31:20,402 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:281) - ----------
2017-12-19 17:31:20,402 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:133) -  setting schema
2017-12-19 17:31:20,407 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:147) -  user to be added id : admin
2017-12-19 17:31:20,407 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:151) -  user added? : true
2017-12-19 17:31:20,410 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:147) -  user to be added id : newUser_1513704107454
2017-12-19 17:31:20,411 INFO  [qtp985655350-11] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:151) -  user added? : true
2017-12-19 17:31:20,412 INFO  [qtp985655350-11] [oxtrust.service.antlr.scimFilter.util.ListResponseUserSerializer] (ListResponseUserSerializer.java:47) -  serialize()
2017-12-19 17:31:20,417 INFO  [qtp985655350-11] [oxtrust.service.antlr.scimFilter.util.ListResponseUserSerializer] (ListResponseUserSerializer.java:47) -  serialize()
2017-12-19 17:31:21,194 INFO  [Thread-824] [gluu.oxtrust.service.status.ldap.LdapStatusTimer] (LdapStatusTimer.java:97) - connectionProvider statistics: LDAPConnectionPoolStatistics(numAvailableConnections=2, maxAvailableConnections=10, numSuccessfulConnectionAttempts=2, numFailedConnectionAttempts=0, numConnectionsClosedDefunct=0, numConnectionsClosedExpired=0, numConnectionsClosedUnneeded=0, numSuccessfulCheckouts=3412, numFailedCheckouts=0, numReleasedValid=3412)
2017-12-19 17:31:43,659 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:121) -  Searching users from LDAP
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:149) - ----------
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:150) -  ### RAW PARAMS ###
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:151) -  filter string =
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:152) -  startIndex = 1
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:153) -  count = 200
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:154) -  sortBy =
2017-12-19 17:31:43,660 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:155) -  sortOrder =
2017-12-19 17:31:43,661 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:156) -  attributes = null
2017-12-19 17:31:43,661 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:266) -  ### CONVERTED PARAMS ###
2017-12-19 17:31:43,661 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:267) -  parsed filter = inum=*
2017-12-19 17:31:43,661 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:268) -  startIndex = 1
2017-12-19 17:31:43,661 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:269) -  count = 200
2017-12-19 17:31:43,661 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:270) -  sortBy = displayName
2017-12-19 17:31:43,662 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:271) -  sortOrder = ascending
2017-12-19 17:31:43,662 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:272) -  attributes = null
2017-12-19 17:31:43,663 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:277) -  ### RESULTS INFO ###
2017-12-19 17:31:43,663 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:278) -  totalResults = 2
2017-12-19 17:31:43,663 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:279) -  itemsPerPage = 2
2017-12-19 17:31:43,663 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:280) -  startIndex = 1
2017-12-19 17:31:43,664 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.BaseScimWebService] (BaseScimWebService.java:281) - ----------
2017-12-19 17:31:43,664 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:133) -  setting schema
2017-12-19 17:31:43,679 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:147) -  user to be added id : admin
2017-12-19 17:31:43,680 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:151) -  user added? : true
2017-12-19 17:31:43,683 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:147) -  user to be added id : newUser_1513704107454
2017-12-19 17:31:43,683 INFO  [qtp985655350-12] [gluu.oxtrust.ws.rs.scim2.UserWebService] (UserWebService.java:151) -  user added? : true
2017-12-19 17:31:43,684 INFO  [qtp985655350-12] [oxtrust.service.antlr.scimFilter.util.ListResponseUserSerializer] (ListResponseUserSerializer.java:47) -  serialize()
2017-12-19 17:31:43,688 INFO  [qtp985655350-12] [oxtrust.service.antlr.scimFilter.util.ListResponseUserSerializer] (ListResponseUserSerializer.java:47) -  serialize()
2017-12-19 17:32:21,195 INFO  [Thread-834] [gluu.oxtrust.service.status.ldap.LdapStatusTimer] (LdapStatusTimer.java:97) - connectionProvider statistics: LDAPConnectionPoolStatistics(numAvailableConnections=2, maxAvailableConnections=10, numSuccessfulConnectionAttempts=2, numFailedConnectionAttempts=0, numConnectionsClosedDefunct=0, numConnectionsClosedExpired=0, numConnectionsClosedUnneeded=0, numSuccessfulCheckouts=3433, numFailedCheckouts=0, numReleasedValid=3433)
2017-12-19 17:33:21,194 INFO  [Thread-845] [gluu.oxtrust.service.status.ldap.LdapStatusTimer] (LdapStatusTimer.java:97) - connectionProvider statistics: LDAPConnectionPoolStatistics(numAvailableConnections=2, maxAvailableConnections=10, numSuccessfulConnectionAttempts=2, numFailedConnectionAttempts=0, numConnectionsClosedDefunct=0, numConnectionsClosedExpired=0, numConnectionsClosedUnneeded=0, numSuccessfulCheckouts=3446, numFailedCheckouts=0, numReleasedValid=3446)
2017-12-19 17:33:34,991 ERROR [qtp985655350-14] [org.gluu.oxtrust.service.uma.UmaPermissionService] (UmaPermissionService.java:115) - Status response for RPT token: '3e1e02af-a685-4b80-b393-4550b6ac7458_CDF8.FDD0.7076.A345.0CC3.D3BB.2A61.7BD2' is invalid
2017-12-19 17:33:49,662 ERROR [qtp985655350-13] [org.gluu.oxtrust.service.uma.UmaPermissionService] (UmaPermissionService.java:115) - Status response for RPT token: '52741a86-68a6-47f7-b90a-846994dd16e6_1135.3E82.5122.993B.5045.B396.6FD5.868C' is invalid
2017-12-19 17:34:19,719 ERROR [qtp985655350-12] [org.gluu.oxtrust.service.uma.UmaPermissionService] (UmaPermissionService.java:115) - Status response for RPT token: '973492a0-d515-460b-9414-e7b5984e0338_A777.8C49.1727.29F0.7E03.D1C3.AF7E.F9DA' is invalid
2017-12-19 17:34:21,194 INFO  [Thread-855] [gluu.oxtrust.service.status.ldap.LdapStatusTimer] (LdapStatusTimer.java:97) - connectionProvider statistics: LDAPConnectionPoolStatistics(numAvailableConnections=2, maxAvailableConnections=10, numSuccessfulConnectionAttempts=2, numFailedConnectionAttempts=0, numConnectionsClosedDefunct=0, numConnectionsClosedExpired=0, numConnectionsClosedUnneeded=0, numSuccessfulCheckouts=3476, numFailedCheckouts=0, numReleasedValid=3476)
2017-12-19 17:34:28,908 INFO  [qtp985655350-17] [org.gluu.oxtrust.ldap.service.OrganizationService] (OrganizationService.java:233) - Starting App version 3.1.1.Final
2017-12-19 17:34:38,545 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustActive' metadata
2017-12-19 17:34:38,546 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustAddresses' metadata
2017-12-19 17:34:38,546 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustEmail' metadata
2017-12-19 17:34:38,546 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustMetaCreated' metadata
2017-12-19 17:34:38,546 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustMetaLastModified' metadata
2017-12-19 17:34:38,547 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustMetaLocation' metadata
2017-12-19 17:34:38,547 ERROR [qtp985655350-12] [org.gluu.oxtrust.ldap.service.AttributeService] (AttributeService.java:558) - Failed to find attribute 'oxTrustPhoneValue' metadata
2017-12-19 17:35:12,249 ERROR [qtp985655350-16] [org.gluu.oxtrust.service.uma.UmaPermissionService] (UmaPermissionService.java:115) - Status response for RPT token: '77156479-38c9-4e98-8a39-b4d6923d667d_CCEF.8552.E34F.4951.86C6.06AC.E1A7.9EE4' is invalid
```

Restarting Gluu and now my SCIM client doesn't work at all with a response code of 400:

ScimTestClient:

```
Exception in thread "main" gluu.scim2.client.exception.ScimInitializationException: Error status 400 Bad Request returned
	at gluu.scim2.client.UmaScimClient.obtainAuthorizedRpt(UmaScimClient.java:181)
	at gluu.scim2.client.UmaScimClient.authorize(UmaScimClient.java:103)
	at gluu.scim2.client.AbstractScimClient.isNeededToAuthorize(AbstractScimClient.java:55)
	at gluu.scim2.client.AbstractScimClient.createUser(AbstractScimClient.java:124)
	at gluu.scim2.client.TestScimClient.addUser(TestScimClient.java:78)
	at gluu.scim2.client.TestScimClient.main(TestScimClient.java:200)
Caused by: gluu.scim2.client.exception.ScimInitializationException: Error status 400 Bad Request returned
	at gluu.scim2.client.UmaScimClient.getAuthorizedRpt(UmaScimClient.java:173)
	at gluu.scim2.client.UmaScimClient.obtainAuthorizedRpt(UmaScimClient.java:179)
	... 5 more
Caused by: org.jboss.resteasy.client.ClientResponseFailure: Error status 400 Bad Request returned
	at org.jboss.resteasy.client.core.BaseClientResponse.createResponseFailure(BaseClientResponse.java:570)
	at org.jboss.resteasy.client.core.BaseClientResponse.createResponseFailure(BaseClientResponse.java:561)
	at org.jboss.resteasy.client.core.BaseClientResponse.checkFailureStatus(BaseClientResponse.java:555)
	at org.jboss.resteasy.client.core.extractors.BodyEntityExtractor.extractEntity(BodyEntityExtractor.java:37)
	at org.jboss.resteasy.client.core.ClientInvoker.invoke(ClientInvoker.java:125)
	at org.jboss.resteasy.client.core.ClientProxy.invoke(ClientProxy.java:88)
	at com.sun.proxy.$Proxy53.requestJwtAuthorizationRpt(Unknown Source)
	at gluu.scim2.client.UmaScimClient.getAuthorizedRpt(UmaScimClient.java:158)
	... 6 more

Process finished with exit code 1
```

oxAuth.log:

```
2017-12-19 17:53:34,513 INFO  [qtp2008017533-10] [org.xdi.oxauth.auth.Authenticator] (Authenticator.java:205) - Authentication success for Client: '@!EF26.C4E5.43A0.DC8A!0001!FF43.BC12!0008!85DD.430F'
2017-12-19 17:53:34,538 ERROR [qtp2008017533-10] [org.xdi.oxauth.uma.service.UmaValidationService] (UmaValidationService.java:222) - Unable to find permissions registered for given ticket:2ed776d7-6aa7-4112-9a1f-d514b53a717a
2017-12-19 17:53:34,539 ERROR [qtp2008017533-10] [org.xdi.oxauth.uma.service.UmaTokenService] (UmaTokenService.java:135) - Exception happened
javax.ws.rs.WebApplicationException: HTTP 400 Bad Request
        at org.xdi.oxauth.model.error.ErrorResponseFactory.throwUmaWebApplicationException(ErrorResponseFactory.java:112) ~[classes/:?]
        at org.xdi.oxauth.model.error.ErrorResponseFactory$Proxy$_$$_WeldClientProxy.throwUmaWebApplicationException(Unknown Source) ~[classes/:?]
        at org.xdi.oxauth.uma.service.UmaValidationService.validateTicket(UmaValidationService.java:223) ~[classes/:?]
        at org.xdi.oxauth.uma.service.UmaTokenService.requestRpt(UmaTokenService.java:82) [classes/:?]
        at org.xdi.oxauth.token.ws.rs.TokenRestWebServiceImpl.requestAccessToken(TokenRestWebServiceImpl.java:106) [classes/:?]
        at org.xdi.oxauth.token.ws.rs.TokenRestWebServiceImpl$Proxy$_$$_WeldClientProxy.requestAccessToken(Unknown Source) [classes/:?]
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[?:1.8.0_112]
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62) ~[?:1.8.0_112]
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[?:1.8.0_112]
        at java.lang.reflect.Method.invoke(Method.java:498) ~[?:1.8.0_112]
        at org.jboss.resteasy.core.MethodInjectorImpl.invoke(MethodInjectorImpl.java:140) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.core.ResourceMethodInvoker.invokeOnTarget(ResourceMethodInvoker.java:295) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.core.ResourceMethodInvoker.invoke(ResourceMethodInvoker.java:249) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.core.ResourceMethodInvoker.invoke(ResourceMethodInvoker.java:236) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.core.SynchronousDispatcher.invoke(SynchronousDispatcher.java:402) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.core.SynchronousDispatcher.invoke(SynchronousDispatcher.java:209) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.plugins.server.servlet.ServletContainerDispatcher.service(ServletContainerDispatcher.java:228) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher.service(HttpServletDispatcher.java:56) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher.service(HttpServletDispatcher.java:51) [resteasy-jaxrs-3.0.21.Final.jar:3.0.21.Final]
        at javax.servlet.http.HttpServlet.service(HttpServlet.java:790) [servlet-api-3.1.jar:3.1.0]
        at org.eclipse.jetty.servlet.ServletHolder.handle(ServletHolder.java:845) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.servlet.ServletHandler$CachedChain.doFilter(ServletHandler.java:1772) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.websocket.server.WebSocketUpgradeFilter.doFilter(WebSocketUpgradeFilter.java:193) [websocket-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.servlet.ServletHandler$CachedChain.doFilter(ServletHandler.java:1759) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.ocpsoft.rewrite.servlet.RewriteFilter.doFilter(RewriteFilter.java:226) [rewrite-servlet-3.4.1.Final.jar:3.4.1.Final]
        at org.eclipse.jetty.servlet.ServletHandler$CachedChain.doFilter(ServletHandler.java:1759) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.xdi.oxauth.audit.debug.ServletLoggingFilter.doFilter(ServletLoggingFilter.java:55) [classes/:?]
        at org.eclipse.jetty.servlet.ServletHandler$CachedChain.doFilter(ServletHandler.java:1751) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.xdi.oxauth.auth.AuthenticationFilter.processJwtAuth(AuthenticationFilter.java:363) [classes/:?]
        at org.xdi.oxauth.auth.AuthenticationFilter.doFilter(AuthenticationFilter.java:98) [classes/:?]
        at org.eclipse.jetty.servlet.ServletHandler$CachedChain.doFilter(ServletHandler.java:1759) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.gluu.oxserver.filters.AbstractCorsFilter.handleNonCORS(AbstractCorsFilter.java:343) [oxcore-server-3.1.1.Final.jar:?]
        at org.gluu.oxserver.filters.AbstractCorsFilter.doFilter(AbstractCorsFilter.java:120) [oxcore-server-3.1.1.Final.jar:?]
        at org.eclipse.jetty.servlet.ServletHandler$CachedChain.doFilter(ServletHandler.java:1759) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.servlet.ServletHandler.doHandle(ServletHandler.java:582) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.ScopedHandler.handle(ScopedHandler.java:143) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.security.SecurityHandler.handle(SecurityHandler.java:548) [jetty-security-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.session.SessionHandler.doHandle(SessionHandler.java:226) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.ContextHandler.doHandle(ContextHandler.java:1180) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.servlet.ServletHandler.doScope(ServletHandler.java:512) [jetty-servlet-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.session.SessionHandler.doScope(SessionHandler.java:185) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.ContextHandler.doScope(ContextHandler.java:1112) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.ScopedHandler.handle(ScopedHandler.java:141) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.ContextHandlerCollection.handle(ContextHandlerCollection.java:213) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.HandlerCollection.handle(HandlerCollection.java:119) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.handler.HandlerWrapper.handle(HandlerWrapper.java:134) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.Server.handle(Server.java:534) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.HttpChannel.handle(HttpChannel.java:320) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.server.HttpConnection.onFillable(HttpConnection.java:251) [jetty-server-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.io.AbstractConnection$ReadCallback.succeeded(AbstractConnection.java:283) [jetty-io-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.io.FillInterest.fillable(FillInterest.java:110) [jetty-io-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.io.SelectChannelEndPoint$2.run(SelectChannelEndPoint.java:93) [jetty-io-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.util.thread.strategy.ExecuteProduceConsume.executeProduceConsume(ExecuteProduceConsume.java:303) [jetty-util-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.util.thread.strategy.ExecuteProduceConsume.produceConsume(ExecuteProduceConsume.java:148) [jetty-util-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.util.thread.strategy.ExecuteProduceConsume.run(ExecuteProduceConsume.java:136) [jetty-util-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.util.thread.QueuedThreadPool.runJob(QueuedThreadPool.java:671) [jetty-util-9.3.15.v20161220.jar:9.3.15.v20161220]
        at org.eclipse.jetty.util.thread.QueuedThreadPool$2.run(QueuedThreadPool.java:589) [jetty-util-9.3.15.v20161220.jar:9.3.15.v20161220]
        at java.lang.Thread.run(Thread.java:745) [?:1.8.0_112]
```

Stopping one of the Gluu servers makes it work. I'm not sure why. It must have something to do with oxAuth.

Attempting to restart secondary node to see if "refreshing" the RPT token with one instance makes the process work again.

Everything is working smoothly now. I'm not sure if I have RPT tokens set to expire, although it seems to be attempting to make new ones above. 

I would assume it also might be my cache, but I never restart the caching mechanism, so it has to be some authorization technique inside oxAuth not permitting my SCIM client.
```

	        RptIntrospectionResponse rptStatusResponse = getStatusResponse(patToken, rptToken);
				if ((rptStatusResponse == null) || !rptStatusResponse.getActive()) {
					log.error("Status response for RPT token: '{}' is invalid", rptToken);
					return authenticationFailure;
				}
```			

Here is the request token failure snippet. I'm unsure of which portion of my scim client is failing to return a positive response.