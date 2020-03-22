## OrganizerProfileActivity.java
En esta Actividad para poder utilizar los fragmentos a continuación, se han llevado a cabo los siguientes cambios:
1. Se ha creado un **FragmentPagerAdapter** que va a permitir representar cada página de los diferentes Tabs como un Fragmento. Dependiendo en que Tab se pulse, se mostrarán los siguientes Fragmentos:
 *  En caso de pulsar "PRÓXIMOS" -> **NextEventsFragmentOrg** 
 * En caso de pulsar "PASADOS" -> **PastEventsFragmentOrg**
 * En caso de pulsar "VALORACIONES" -> **EventsRatingsFragment**
2. Cada uno de los Fragmentos citados anteriormente extiende de la clase **Fragment**.

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag1.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag2.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag3.png" width="300px"/>
</p>
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/InfoOrgFrag.png" width="300px"/>


</p>