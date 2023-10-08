<div align="center">

| `Contents` |
| ---------- |
| [How Consumer gets object references in Dagger](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Some-theory-about-component-and-scope-relationship#how-consumer-gets-object-references-in-dagger) |
| [How Consumer gets object references in Dagger](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Some-theory-about-component-and-scope-relationship#how-consumer-gets-object-references-in-dagger-1) |
| [Relationship between components](https://github.com/devrath/DroidDi/wiki/Dagger-%E2%80%90-Some-theory-about-component-and-scope-relationship#relationship-between-components) |

</div>


## `How Consumer gets object references in Dagger`

<div align="center">

![Untitled drawio](https://github.com/devrath/DroidDi/assets/1456191/3c6c70a4-1399-42b6-a407-310c93858e6a)

</div>

## `How Consumer gets object references in Dagger`

<div align="center">

![Untitled drawio (1)](https://github.com/devrath/DroidDi/assets/1456191/0be68508-918f-4feb-a792-dd9ba650dce6)

</div>

* In a `dagger` there can be multiple `components` and the `consumer` might have to get the objects from all the components
* So whatever the requirements of the `consumer`, The `consumer` requests from corresponding `components`.
* The component finds the object(if exists) and provides it from `@Inject` annotated constructor or from a `@Module`.
* The `component` could be defined at an `application level`, `activity level`, or `fragment level`.

## `Relationship between components`

<div align="center">

![Untitled drawio (2)](https://github.com/devrath/DroidDi/assets/1456191/4f96fd4b-9f83-4cbf-b852-16829c08d9e2)

</div>

* Now the `consumer` can request in such a way that, Say consumer requests some object references from a fragment component, and the fragment component can request some object references from an application component.
* Thus there can be a relationship between the components and thus a dependency.
* Now finally the fragment component will be the one that gives the references to the `consumer`.


