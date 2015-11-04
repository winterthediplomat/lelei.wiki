The following code is a commented sample of a valid XML source file.

```xml
<!-- everything starts with a <protocol> tag. -->
<protocol>
  <!-- the long name of the protocol. it should be descriptive -->
  <protocolname>Lelei Protocol</protocolname>
  <!-- a short name for the protocol. it will be used by wireshark expressions,
       so keep it short and without spaces! -->
  <protocolshort>lelei</protocolshort>
  <!--
     WSGD assumes that every message you will send in your protocol
     will have a common header (only one!), with at least one field that
     the dissector plugin will use to match the received packet
     with the correct structure definition.
     The Header is just a structure, so check structures spec
     to know what you can use or can't.
  -->
  <header>
    <name>muhheader</name>
    <fields>
      <field type="uint16">PacketID</field>
    </fields>
    <!--
     Headers will require an additional field, `id_field_name`,
     which contains the name of the field that will be used by
     WSGD to match received packets and structure definitions. 

    While not checked by Lelei (yet!), WSGD enforces the requirement
    of it being an actual field of the header.
    -->
    <id_field_name>PacketID</id_field_name>
  </header>
  <structures>
    <!--
    A structure describes, well, the structure of a packet.

    You may have several structures, each one with its own,
    very personal, `struct_id` and its `name`.

    A structure should have at least one field. You don't need
    to add a field of type `header`, as it is added automatically on top of the structure
    in the corresponding WireShark generic dissector.
    -->
    <structure>
      <!-- it should match the time of `header.id_field_name` -->
      <struct_id>10100</struct_id>
      <!-- the name of the structure. don't use whitespaces. -->
      <name>stdUDPHeader</name>
      <fields>
        <!--
        Fields are the description of a single value.
        the text between tags is the name of the field.

        fields may have several attributes:
        * type: [Wireshark types](http://wsgd.free.fr/fdesc_format.html#basic).
        * [repeated]: how many times the field is repeated.
                      if a integer is specified and it's higher than 1, an array
                      will be created.
        other fields are allowed but not used by the wireshark builder right now.
        -->
        <field type="uint16">MessageID</field>
        <field type="uint16">MessageLenght</field>
        <field type="uint32">MessageCount</field>
        <field type="int64">MessageSendTime</field>
        <field type="uint32">MessageChecksum</field>
      </fields>
      <!-- you can specify a byte order. correct values are {big_endian, little_endian, as_host} -->
      <byte_order>big_endian</byte_order>
    </structure>
  </structures>
</protocol>
```