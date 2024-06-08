```puml
@startuml

--> "main.cpp" : app_main
"main.cpp" --> CHIPDeviceManager : GetInstance
"main.cpp" --> CHIPDeviceManager : Init(instance of AppDeviceCallbacks)

"attribute-table.cpp" --> ChipDeviceManager : MatterPostAttributeChangeCallback
ChipDeviceManager --> CHIPDeviceManager : GetInstance
ChipDeviceManager <.. CHIPDeviceManager : return instance of CHIPDeviceManagerCallbacks
ChipDeviceManager --> CHIPDeviceManagerCallbacks: PostAttributeChangeCallback

@enduml

```

| caller | path |
| -- | -- |
| attribute-table.cpp | src/app/util/attribute-table.cpp |
| main.cpp | examples/all-clusters-app/esp32/main/main.cpp |
| AppDeviceCallbacks | examples/all-clusters-app/esp32/main/include/DeviceCallbacks.h |
| CommonDeviceCallbacks | examples/platform/esp32/common/CommonDeviceCallback.h |
| ChipDeviceManager | examples/platform/esp32/common/CHIPDeviceManager.h |
| ChipDeviceManagerCallbacks | examples/platform/esp32/common/CHIPDeviceManager.h |
