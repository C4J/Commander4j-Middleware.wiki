# PDF_PRINT Map Configuration
**config.xml**
````xml
    <map id="map428" enabled="Y" description="GEN PDF Document to printer queue.">
        <input id="in1" description="Read PDF Document">
            <type>PDF_PRINT</type>
            <path>./interface/input/428 (GEN Print PDF)</path>
            <mask/>
            <pollingInterval>1000</pollingInterval>
            <XSLT/>
        </input>

        <output id="out1" enabled="Y" description="Print PDF Document to HP8600">
            <path>./interface/output/428 (GEN Print PDF)</path>
            <type>PDF_PRINT</type>
            <queueName>HP8600</queueName>
            <XSLT/>
        </output>
    </map>
````

This Connector is designed to automatically print PDF files whenever they are found in the nominated directory.
You will notice that you can specify the name of a print queue in the element `<queueName>HP8600</queueName>`
