# imt2200_actividad1
aparte de lo que se pedia implemente otro mapa que muestra las comunas con diferentes colores.

para esto cambie estas lineas:
Z=manz['TOTAL_PERS']
manz.plot(ax=ax, column='TOTAL_PERS', cmap='Reds', legend=True, vmin=0, vmax=1000)

por esta:
manz.plot(ax=ax, column='NOM_COMUNA', cmap='tab20', legend=True) 

esto asigna un color distinto a cada comuna (paleta tab20).
