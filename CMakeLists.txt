idf_component_register(
    SRCS "src/I2SClocklessLedDriver.cpp"
    INCLUDE_DIRS "src"
    REQUIRES esp_driver_gpio esp_hw_support
)
