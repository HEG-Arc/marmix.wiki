```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.erpsim.hec.ca/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:getSimState>
         <!--Optional:-->
         <arg0>
                        <displayingAllNews>false</displayingAllNews>
            <erpClient>605</erpClient>
            <erpSystem>ucctumI02</erpSystem>
            <erpSystemList>
               <erpSystemListElement>ucctumI02</erpSystemListElement>
            </erpSystemList>
            <loggedOut>false</loggedOut>
            <password>******</password>
            <role>TEAM_MEMBER</role>
            <simulationNumber>01</simulationNumber>
            <teamId>0</teamId>
            <updated>false</updated>
            <username>******</username>

         </arg0>
         <arg1>-1</arg1>
         <arg2>0</arg2>
      </ws:getSimState>
   </soapenv:Body>
</soapenv:Envelope>
```