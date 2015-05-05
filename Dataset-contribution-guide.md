This page describes the data structure used by OpenRTS. 
 - Dataset is engine-independant,
 - Stored in XML catalogs,
 - Editable at runtime.

It is stored in _assets/data_ directory. Whatever the files' names, the directories, and the place you store a XML definition, the engine will read every thing at every change, and build a library with all defintion.

That means you can store all units in a file and all weapons in another, or mix a unit with its weapons, turrets, projectiles... in a single file. All in any directory tree.

Each file must have a <catalog> markup, containing all definitions like this : 
`<catalog>

    <[definition type] id="[definition id]">

        <[field1] value="..."/>

        <[field2].../>

        ...

    </[definition type]>

</catalog>`

