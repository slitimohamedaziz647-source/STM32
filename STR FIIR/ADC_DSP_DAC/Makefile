# Makefile de verification (arm-none-eabi-gcc). Dans CubeIDE, le build se fait via le projet (.cproject).
TARGET = ADC_DSP_DAC
BUILD  = build
CC = arm-none-eabi-gcc
OBJCOPY = arm-none-eabi-objcopy
SIZE = arm-none-eabi-size

HAL = Drivers/STM32F4xx_HAL_Driver/Src
HAL_SRCS = $(addprefix $(HAL)/, \
  stm32f4xx_hal.c stm32f4xx_hal_cortex.c stm32f4xx_hal_dma.c stm32f4xx_hal_dma_ex.c \
  stm32f4xx_hal_adc.c stm32f4xx_hal_adc_ex.c stm32f4xx_hal_dac.c stm32f4xx_hal_dac_ex.c \
  stm32f4xx_hal_gpio.c stm32f4xx_hal_rcc.c stm32f4xx_hal_rcc_ex.c \
  stm32f4xx_hal_pwr.c stm32f4xx_hal_pwr_ex.c stm32f4xx_hal_flash.c stm32f4xx_hal_flash_ex.c \
  stm32f4xx_hal_flash_ramfunc.c stm32f4xx_hal_exti.c stm32f4xx_hal_tim.c stm32f4xx_hal_tim_ex.c)

C_SRCS = Core/Src/main.c Core/Src/stm32f4xx_it.c Core/Src/stm32f4xx_hal_msp.c \
         Core/Src/system_stm32f4xx.c Core/Src/syscalls.c Core/Src/sysmem.c \
         Drivers/CMSIS/DSP/Source/arm_fir_f32.c Drivers/CMSIS/DSP/Source/arm_fir_init_f32.c \
         $(HAL_SRCS)
ASM_SRCS = Startup/startup_stm32f407vgtx.s

DEFS = -DUSE_HAL_DRIVER -DSTM32F407xx -DARM_MATH_CM4
INCS = -ICore/Inc -IDrivers/STM32F4xx_HAL_Driver/Inc -IDrivers/STM32F4xx_HAL_Driver/Inc/Legacy \
       -IDrivers/CMSIS/Device/ST/STM32F4xx/Include -IDrivers/CMSIS/Include \
       -IDrivers/CMSIS/DSP/Include -IDrivers/CMSIS/DSP/PrivateInclude
MCU = -mcpu=cortex-m4 -mfpu=fpv4-sp-d16 -mfloat-abi=hard -mthumb
CFLAGS = $(MCU) $(DEFS) $(INCS) -Og -g3 -Wall -ffunction-sections -fdata-sections --specs=nano.specs
LDFLAGS = $(MCU) -TSTM32F407VGTX_FLASH.ld --specs=nosys.specs --specs=nano.specs \
          -Wl,-Map=$(BUILD)/$(TARGET).map,--gc-sections -static -Wl,--start-group -lc -lm -Wl,--end-group

OBJS = $(addprefix $(BUILD)/,$(C_SRCS:.c=.o)) $(addprefix $(BUILD)/,$(ASM_SRCS:.s=.o))

all: $(BUILD)/$(TARGET).elf $(BUILD)/$(TARGET).hex
$(BUILD)/%.o: %.c
	@mkdir -p $(dir $@)
	$(CC) -c $(CFLAGS) $< -o $@
$(BUILD)/%.o: %.s
	@mkdir -p $(dir $@)
	$(CC) -c $(MCU) -x assembler-with-cpp $< -o $@
$(BUILD)/$(TARGET).elf: $(OBJS)
	$(CC) $(OBJS) $(LDFLAGS) -o $@
	$(SIZE) $@
$(BUILD)/$(TARGET).hex: $(BUILD)/$(TARGET).elf
	$(OBJCOPY) -O ihex $< $@
clean:
	rm -rf $(BUILD)
.PHONY: all clean
