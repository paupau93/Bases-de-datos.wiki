$ mongo
> use admin
> db.auth("root", "passw")
> use mibd
> db.amigos.insert({nombre: "Juan", telefono: 663423534, direccion: "Rue del Percebe"})
> db.amigos.find()
> db.amigos.remove({telefono: 663423534}) // borra el campo unicamente
> db.amigos.update({nombre: "Juan"},{nombre: "Juan"}) // cambia el valor del campo
> db.amigos.update({nombre: "Juan"},{$set:{telefono: 610334455, edad: 28 }}) // añade campos
> db.dropDatabase()  // CUIDADO, borra la bd en la que nos encontramos.