Group is an easy way to bundle aliases together so that you can find and share them. A group name will appear behind your alias statement after you generate one. 

You can add an alias to a group by calling

`aka g hello="echo helloworld" --group world`

You can find a group by calling 

`aka find -g world`

You can export all the aliases inside world group. 
`aka export world`

Or You can export all the aliases into world.aka. 
`aka export world --name world`