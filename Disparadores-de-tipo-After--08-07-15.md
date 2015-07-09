Disparadores de tipo After Comúnmente se usan para automatizar tareas

PROBLEMA: Se desea realizar un backuo en su sistemas de base de datos en oracle.Se tiene la tabla y se requiere que al guardar un usuario se generen 2 registros en las tablas siguientes

Usuario_xxx
nombre varchar2(120),
edad integer,

Se debera aplicar la siguiente regla:
Al insertat un usuario cuya edad sea menor de 18 años se debera ademas guardar en la tabla
xxx_menores
Si es mayor o igual a18, debera guardase ademas e la tabla mayores_xxx

///////////////////////CODE///////////////////////////////////////
create table usuario_xxx(nombre varchar2(120), edad integer);

create table xxx_menores(nombre varchar2(120), edad integer);

create table xxx_mayores(nombre varchar2(120), edad integer);

create or replace trigger respaldo_xxx after insert on usuario_xxx
for each row
begin
if :NEW.edad < 18 then
insert into xxx_menores values (:NEW.nombre, :NEW.edad);
else
INSERT into xxx_mayores values (:NEW.nombre, :NEW.edad);
end if;
end;
 