Hoy veremos busquedas usando jdbc y los RESULTSET
Verificar que tengas :
-Tabla Producto
-Procedimiento guardar_producto
-Vimos un insert desde interfaz de usuario

/////////////////////Preparamos/////////////////////////////////////////////////////////
create table producto(
id_producto integer,
nombre varchar2(180),   
costo float
);
create or replace procedure guardar_producto(my_id in integer,
my_nombre in varchar2,
my_costo in float)
as 
begin
insert into producto values(my_id, my_nombre, my_costo);
end;

create or replace trigger disparador_producto before insert on producto for 
each row 
begin
if :new.costo <0 then
--lanzamos excepcion
raise_application_error(-20001,'no pouedes introducir costos menores que ceros');
end if;
end;
///////////////////////////////////////////////////////////////////////////////////////

