1. SELECT nombre FROM ciclistas c JOIN etapa e ON c.dorsal=e.dorsal;

2. SELECT nombre FROM ciclistas c JOIN llevar l ON c.dorsal=l.dorsal JOIN maillot m ON l.codigo=m.codigo WHERE m.color='verde';

3. SELECT e.nomeq,m.tipo FROM equipo e JOIN ciclista c ON e.nomeq=c.nomeq JOIN llevar l ON c.dorsal=l.dorsal JOIN maillot m ON l.codigo=m.codigo WHERE m.tipo='regularidad';

4. SELECT e.nomeq FROM equipo e JOIN ciclista c ON e.nomeq=c.nomeq WHERE c.edad<30;

5. SELECT c.nombre FROM ciclista c JOIN etapa e ON c.dorsal=e.dorsal WHERE e.llegada='Almeria';

6. SELECT nompuerto, categoria, pendiente FROM puerto p JOPIN ciclista c ON p.dorsal=c.dorsal WHERE c.nomeq='kelme';

7. SELECT nombre FROM ciclista c JOIN llevar l ON c.dorsal=l.dorsal JOIN maillot , ON l.codigo=m.codigo WHERE tipo ='sprint especial';

8. SELECT AVG(edad) FROM ciclistas WHERE c.nomeq='Banesto';

9. SELECT nombre FROM ciclista c JOIN equipo e ON c.nomeq=e.nomeq WHERE c.nombre='Pedro delgado';

10. SELECT nombre FROM ciclista WHERE edad =(SELECT edad FROM ciclista ORDER BY edad DESC unit 1);