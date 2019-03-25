Подготовительные команды печати:
```cpp
out << "G21" << endl; // metric values
out << "G90" << endl; // absolute coordinates
out << "M82" << endl; // absolute extrusion mode
out << "G28 X0 Y0 Z0" << endl; // initial position
out << "G0 Z100" << endl; // lowering table before heating
out << "M140 S" << parameters.table_temperature << endl; // turning on the table heating
out << "M190" << endl; // waiting for table temperature
out << "M104 S" << parameters.nozzle_temperature << endl; // turning on the extruder heating
out << "M109" << endl; // waiting for extruder temperature
out << "G0 Z0" << endl; // initial position
out << "G92 E0" << endl; // clears the amount of extruded plastic
```
Заключительные команды печати:
```cpp
out << "M104 S0" << endl; // turning off the extruder heating
out << "M140 S0" << endl; // turning off the table heating
out << "G0 X0 Y0 Z" << parameters.printer_height << endl; // lowering table
out << "M18" << endl; // engine power off
```