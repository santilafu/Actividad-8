# 📝 Actividad 8: Diseño y modelado de la BBDD con ORM

En este ejercicio se ha realizado el diseño de la base de datos de la aplicación utilizando una herramienta ORM. El objetivo es representar gráficamente la estructura de las entidades, sus atributos y las relaciones entre ellas, así como crear una entidad dentro del ORM y gestionar transacciones correctamente desde el código.

## 📌 1. Herramienta ORM utilizada

Para esta actividad se ha utilizado JPA Buddy, un plugin integrado en IntelliJ IDEA que permite:

- Crear entidades JPA a partir de diagramas.

- Generar relaciones automáticamente.

- Visualizar estructuras ORM.

- Sincronizar código con modelo.

## 📌 2. Diagrama ORM de la aplicación

El diagrama generado representa la base de datos de la ONG:

### **Entidades incluidas**
🟦 ClienteONG

- idOrganizacion (PK)

- nombreOrganizacion

- paisOrganizacion

- tiposOrganizacion

🟩 PersonaContacto

- idContacto (PK)

- nombre

- telefono

- idOrganizacion (FK)

### **Relaciones**
````
ClienteONG        1  ──────── *    PersonaContacto
````

Esto indica que una organización puede tener varias personas de contacto, pero cada persona pertenece solo a una organización.

## 📌 3. Ejemplo de clase creada en la herramienta ORM

Desde JPA Buddy se creó la siguiente entidad:
````java
@Entity
@Table(name = "clienteong")
public class ClienteONG {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int idOrganizacion;

    @Column(nullable = false)
    private String nombreOrganizacion;

    private String paisOrganizacion;

    private String tiposOrganizacion;

    @OneToMany(mappedBy = "organizacion", cascade = CascadeType.ALL)
    private List<PersonaContacto> contactos = new ArrayList<>();
}
````

La herramienta configura automáticamente:

- Claves primarias

- Relaciones OneToMany

- Tipos de datos

- Mapeos a tablas

## 📌 4. Gestión de transacciones en la aplicación

Hibernate requiere abrir y cerrar transacciones manualmente para garantizar la integridad de la BBDD.

Ejemplo utilizado:
````java
Session session = sessionFactory.openSession();
Transaction tx = null;

try {
    tx = session.beginTransaction();

    ClienteONG ong = new ClienteONG("EcoWorld", "España", "Pública");
    session.persist(ong);

    tx.commit(); // Guarda los datos en BBDD
} catch (Exception e) {
    if (tx != null) tx.rollback(); // Revierte cambios si hay error
} finally {
    session.close();
}
````

Con este esquema se garantiza que:

- Los datos se guardan solo cuando todo funciona correctamente.

- Los errores no rompen la base de datos.

- Las operaciones sobre entidades son seguras.
