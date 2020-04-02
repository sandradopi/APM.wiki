## OrganizerProfileActivity.java
En esta Actividad para poder utilizar los siguientes fragmentos se han tenido que realizar los siguientes cambios:
1. Se ha creado una clase **SectionsPagerAdapterOrg.java** que extiende de FragmentPagerAdapter que va a permitir representar cada página de los diferentes Tabs como un Fragmento. Dependiendo en que Tab se pulse, se mostrarán los siguientes Fragmentos:
 *  En caso de pulsar "PRÓXIMOS" -> **NextEventsFragmentOrg.java** 
 * En caso de pulsar "PASADOS" -> **PastEventsFragmentOrg.java**
 * En caso de pulsar "VALORACIONES" -> **EventsRatingsFragment.java**
2. Cada uno de los Fragmentos citados anteriormente extiende de la clase **Fragment**.
3. Establezca el PagerAdapter que proporcionará las vistas: **_viewPager.setAdapter(sectionsPagerAdapter);_**
4. Y finalmente hacemos que los cambios en el TabLayout se reflejen automáticamente en el ViewPager: **_tabs.setupWithViewPager(viewPager);_**

<p align="center">
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag1.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag2.png" width="300px"/>
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/OrgFrag3.png" width="300px"/>
</p>
En cuanto al fragmento que visualiza un diálogo con datos básicos del organizador, se han llevado a cabo los siguientes cambios:

1. Se ha creado la clase **OrganizerInfoDialog.java** que extiende de DialogFragment.
2. Devolvemos el el FragmentManager para interactuar con el fragmento asociado con la actividad.
3. Al la operación _**dialogo.show()**_ le pasamos el FragmentManager, de esta forma cada vez que se pulse el botón, este mostrará el dialogo, que ha sido implementado como un fragmento.
<p align="center">
  <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/InfoOrgFrag.png" width="300px"/>


</p>

## UserProfileActivity.java
En esta Actividad para poder utilizar los siguientes fragmentos se han tenido que realizar los siguientes cambios (mismo proceso que en la actividad previa: **OrganizerProfileActivity.java**):
1. Se ha creado una clase **SectionsPagerAdapter.java** que extiende de FragmentPagerAdapter que permite representar cada página de los diferentes Tabs como un Fragmento. Dependiendo en que Tab se pulse, se mostrarán los siguientes Fragmentos:
 *  En caso de pulsar "PRÓXIMOS" -> **NextEventsFragment.java** 
 * En caso de pulsar "PASADOS" -> **PastEventsFragment.java**
2. Cada uno de los Fragmentos citados anteriormente extiende de la clase **Fragment**.
3. Establezca el PagerAdapter que proporcionará las vistas: **_viewPager.setAdapter(sectionsPagerAdapter);_**
4. Y finalmente hacemos que los cambios en el TabLayout se reflejen automáticamente en el ViewPager: **_tabs.setupWithViewPager(viewPager);_**

<p align="center">
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilUsuario_ProximosConFragmento.jpg" width="300px"/>
 <img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/PerfilUsuario_PasadosConFragmento.png" width="300px"/>
</p>

## EventInfoActiviy.java

Para poder añadir la información del evento como un fragmento:

1. Se ha creado la clase EventoInfoFragment.java
2. Y su correspondiente layout fragment_event_info.xml
3. Se ha añadido este fragmento a la actividad Perfil Evento
4. También se ha añadido a la vista en Landscape de la actividad Eventos Recomendados

<p align="center">
<img src="https://github.com/sandradopi/APM/blob/master/DOC//Landscapes/RecomendadosLandscape.png" />
</p>

<p align="center">
<img src="https://github.com/sandradopi/APM/blob/master/DOC/UIs/perfil-evento.png" width="300px"/>
</p>


