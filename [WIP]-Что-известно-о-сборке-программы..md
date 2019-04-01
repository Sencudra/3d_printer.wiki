### Описание
Для сборки программы сейчас используется альтеровский DS-5, для копирования на карту памяти нужно что-то, что понимает ext4. 

### Изменения в makefile
Что изменено со времен давних:
1. флаг -lstdc++ либо (g++ вместо gcc), ибо, господа, gcc - это для компиляции СИ, а не плюсов. g++ использует gcc + подключает C++ либы
2. -pthread - пресвятая многопоточность.
3. В папку lib добавлен файлик libstdc++.so.6 из ds-5.

### Makefile
	TARGET = printer
	CURR_DIR = $(dir $(abspath $(lastword $(MAKEFILE_LIST))))

	ALT_DEVICE_FAMILY ?= soc_cv_av
	SOCEDS_ROOT ?= $(SOCEDS_DEST_ROOT)
	HWLIBS_ROOT = $(SOCEDS_ROOT)/ip/altera/hps/altera_hps/hwlib
	CROSS_COMPILE = arm-linux-gnueabihf-
	CFLAGS = -g -Wall -std=c++11 -pthread -D$(ALT_DEVICE_FAMILY) -I$(HWLIBS_ROOT)/include/$(ALT_DEVICE_FAMILY) -I$(HWLIBS_ROOT)/include/
	LDFLAGS =  -g -Wall -std=c++11 -lstdc++ 
	CC = $(CROSS_COMPILE)gcc
	ARCH = arm

	build: $(TARGET)
	$(TARGET): main.o
		$(CC) $(LDFLAGS)  $^ -o $@  

	%.o : %.cpp
		$(CC) $(CFLAGS) -c $< -o $@

	.PHONY: clean
	clean:
		rm -f $(TARGET) *.a *.o *~ 





