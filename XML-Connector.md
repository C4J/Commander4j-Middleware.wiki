
````xml

````

````xml

````

````xsl
    <map id="map130" enabled="Y"
        description="C4J ProdDec XML to C4J Pallet Move XML">
        <input id="in1" description="Read C4J Prod Dec XML">
            <type>XML</type>
            <path>./interface/input/130 (NES C4J Production Declaration)</path>
            <mask/>
            <pollingInterval>1000</pollingInterval>
            <XSLT/>
        </input>

        <output id="out1" enabled="Y" description="Write C4J Pallet Move XML">
            <condition>
                <param1 type="xquery">/message/messageData/palletMove/pallet/fromLocation</param1>
                <comparitor>NOT EQUAL</comparitor>
                <param2 type="xquery">/message/messageData/palletMove/pallet/toLocation</param2>
            </condition>
            <path>./interface/output/130 (NES C4J Pallet Move XML)</path>
            <type>XML</type>
            <XSLT>C4J_ProdDec_to_PalletMove.xsl</XSLT>
        </output>
    </map>

````
