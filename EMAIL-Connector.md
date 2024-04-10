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

The email connector provides an automated method of sending files via email. It's currently a "send only" connector so it does not have the ability to check for incomming emails.

If we look at the example configuration above we can see that both the input and output types are defined as `<type>EMAIL</type>`.

The way the system works is that you specify a folder and file type (mask) that you want to detect on the input connector side and the destination / subject / message on the output side.

Rather than putting email addresses in the middleware config directly the output map lets you specify a distribution list  `<emailListID>PDF</emailListID>`

The email addressed associated with the emailListID are held in the email.xml configuration file. See [[Email Configuration]] for additional information on this file.

````xml
<?xml version="1.0" encoding="UTF-8"?>
<emailSettings>

    <configuration>
        <property name="mail.smtp.auth" value="true"/>
        <property name="mail.smtp.starttls.enable" value="true"/>
        <property name="mail.smtp.host" value="smtp.gmail.com"/>
        <property name="mail.smtp.socketFactory.port" value="465"/>
        <property name="mail.smtp.user" value="dummye@gmail.com"/>
        <property name="mail.smtp.password" value="esadkdoiidfvtbdi"/>
        <property name="mail.smtp.socketFactory.class" value="javax.net.ssl.SSLSocketFactory"/>
        <property name="mail.smtp.auth" value="true"/>
        <property name="mail.smtp.port" value="465"/>
        <property name="mail.smtp.from" value="dummy@gmail.com"/>
    </configuration>

    <distributionList id="Monitor" enabled="Y" maxFrequencyMins="0">
        <toAddressList>dummy@gmail.com</toAddressList>
    </distributionList>

    <distributionList id="Error" enabled="Y" maxFrequencyMins="5">
        <toAddressList>dummy@gmail.com</toAddressList>
    </distributionList>
    
    <distributionList id="Excel" enabled="Y" maxFrequencyMins="5">
        <toAddressList>dummy@gmail.com</toAddressList>
    </distributionList>

</emailSettings>
````

You will see there are several `distributionList` entries above and you can create new ones if you want. Each section has the following attributes.

