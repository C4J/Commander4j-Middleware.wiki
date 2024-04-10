````xml
    <map id="map02" enabled="Y" description="Email Send PDF">
        <input id="in1" description="Read File">
            <type>EMAIL</type>
            <mask>pdf</mask>
            <path>./interface/input/421 (GEN Email Send)</path>
            <pollingInterval>2000</pollingInterval>
        </input>
        <output id="out1" enabled="Y" description="Send Email">
            <path>./interface/output/421 (GEN Email Send)</path>
            <type>EMAIL</type>
            <subject>Test email of PDF document</subject>
            <message>PDF Attached.</message>
            <emailListID>PDF</emailListID>
        </output>
    </map>
````