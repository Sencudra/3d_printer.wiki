```
cmake_minimum_required(VERSION 3.12)
project(3d_printer)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED on)

add_executable(3d_printer
        HPS/main.cpp

        HPS/mechanics/Controller/commands.cpp
        HPS/mechanics/Controller/MechanicsController.cpp
        HPS/mechanics/Controller/MechanicsController.h

        HPS/mechanics/HPS_HEADER.h
        HPS/mechanics/TemperatureADC.h

        HPS/printer/Controller/PrinterController.cpp
        HPS/printer/Controller/PrinterController.h
        HPS/printer/Controller/GCodeCommands.cpp
        HPS/printer/GCodeParser/GCodeParser.cpp
        HPS/printer/GCodeParser/GCodeParser.h
        HPS/printer/dict.h
        HPS/printer/types.h
        HPS/printer/configuration.h

        HPS/screen/Controller/ScreenController.cpp
        HPS/screen/Controller/ScreenController.h
        HPS/screen/uart/uart.cpp
        HPS/screen/uart/uart.h
        HPS/screen/pageobjects/base_page.cpp
        HPS/screen/pageobjects/control_page.cpp
        HPS/screen/pageobjects/home_page.cpp
        HPS/screen/pageobjects/loading_page.cpp
        HPS/screen/pageobjects/print_page.cpp
        HPS/screen/pageobjects/settings_page.cpp
        HPS/screen/pageobjects/pages.h
        )
```