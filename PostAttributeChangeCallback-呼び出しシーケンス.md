```puml
@startuml

--> main.cpp : app_main
main.cpp --> CHIPDeviceManager : GetInstance
main.cpp --> CHIPDeviceManager : Init(instance of AppDeviceCallbacks)

attribute-table.cpp--> ChipDeviceManager.h : MatterPostAttributeChangeCallback
ChipDeviceManager.h --> CHIPDeviceManager : GetInstance
ChipDeviceManager.h <.. CHIPDeviceManager : return instance of CHIPDeviceManagerCallbacks
ChipDeviceManager.h --> CHIPDeviceManagerCallbacks: PostAttributeChangeCallback

@enduml

```

| caller | path |
| -- | -- |
| attribute-table.cpp | src/app/util/attribute-table.cpp |
| main.cpp | examples/all-clusters-app/esp32/main/main.cpp |
| AppDeviceCallbacks | examples/all-clusters-app/esp32/main/include/DeviceCallbacks.h |
| CommonDeviceCallbacks | examples/platform/esp32/common/CommonDeviceCallback.h |
