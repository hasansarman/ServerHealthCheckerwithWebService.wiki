`<application xmlns="http://wadl.dev.java.net/2009/02">`
`<doc xmlns:jersey="http://jersey.java.net/" jersey:generatedBy="Jersey: 2.7 2014-03-12 18:11:31"/>`
`<doc xmlns:jersey="http://jersey.java.net/" jersey:hint="This is simplified WADL with user and core resources only. To get full WADL with extended resources use the query parameter detail. Link: http://xxx.xxx.xxx.xxx:9898/application.wadl?detail=true"/>`
`<grammars/>`
`<resources base="http://xxx.xxx.xxx.xxx:9898/">`
`<resource path="/StatusWebServiceRest">`
`<resource path="JsonBASE_INFO/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="JsonBASE_INFO" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_NETWORK_PARAMS/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_NETWORK_PARAMS" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_FILESYSTEM/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_FILESYSTEM" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="JsonStatusFULL/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="JsonStatusFULL" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="rest">`
`<method id="test" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="{path : .*}">`
`<method id="options" name="OPTIONS">`
`<response/>`
`</method>`
`</resource>`
`<resource path="Json_DISPLAYS/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_DISPLAYS" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_SENSORS/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_SENSORS" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_POWERSOURCE/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_POWERSOURCE" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_PROCESSES/{username}/{password}/{input}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="input" style="template" type="xs:int"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_PROCESSES" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_DISKS/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_DISKS" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="FIXED_REFRESHED_FULL_DATA/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="FIXED_REFRESHED_FULL_DATA" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_USBS/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_USBS" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="FIXED_REFRESHED_IMPORTANT_SUMMARY/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="FIXED_REFRESHED_IMPORTANT_SUMMARY" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_IMPORTANT_SUMMARY/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_IMPORTANT_SUMMARY" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_CPU_LOADS/{username}/{password}/{input}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="input" style="template" type="xs:int"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_CPU_LOADS" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_SMALL_SUMMARY/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_SMALL_SUMMARY" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="FIXED_REFRESHED_SMALL_SUMMARY/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="FIXED_REFRESHED_SMALL_SUMMARY" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`<resource path="Json_NETWORK/{username}/{password}">`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="password" style="template" type="xs:string"/>`
`<param xmlns:xs="http://www.w3.org/2001/XMLSchema" name="username" style="template" type="xs:string"/>`
`<method id="Json_NETWORK" name="GET">`
`<response>`
`<representation mediaType="application/json"/>`
`<representation mediaType="application/javascript"/>`
`</response>`
`</method>`
`</resource>`
`</resource>`
`</resources>`
`</application>`