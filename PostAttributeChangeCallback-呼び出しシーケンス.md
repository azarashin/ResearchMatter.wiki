```puml
@startuml

-> "main.cpp" : app_main
activate "main.cpp"
  "main.cpp" --> CHIPDeviceManager : GetInstance
  activate CHIPDeviceManager
    deactivate CHIPDeviceManager
  "main.cpp" --> CHIPDeviceManager : Init(instance of AppDeviceCallbacks)
  activate CHIPDeviceManager
    deactivate CHIPDeviceManager
  deactivate "main.cpp"

"attribute-table.cpp" --> ChipDeviceManager : MatterPostAttributeChangeCallback
activate ChipDeviceManager
  ChipDeviceManager --> CHIPDeviceManager : GetInstance
  activate CHIPDeviceManager 
    return instance of CHIPDeviceManagerCallbacks
    deactivate CHIPDeviceManager 
  ChipDeviceManager --> CHIPDeviceManagerCallbacks: PostAttributeChangeCallback
  activate CHIPDeviceManagerCallbacks
    deactivate CHIPDeviceManagerCallbacks
  deactivate ChipDeviceManager

@enduml

```

```puml
@startuml

-> "main.cpp" : app_main
activate "main.cpp"
  
  "main.cpp" --> DataModelCallbacks: SetInstance
  activate CHIPDeviceManager
    deactivate CHIPDeviceManager
  "main.cpp" --> CHIPDeviceManager : Init(instance of AppDeviceCallbacks)
  activate CHIPDeviceManager
    deactivate CHIPDeviceManager
  deactivate "main.cpp"

"attribute-table.cpp" --> ChipDeviceManager : MatterPostAttributeChangeCallback
activate ChipDeviceManager
  ChipDeviceManager --> CHIPDeviceManager : GetInstance
  activate CHIPDeviceManager 
    return instance of CHIPDeviceManagerCallbacks
    deactivate CHIPDeviceManager 
  ChipDeviceManager --> CHIPDeviceManagerCallbacks: PostAttributeChangeCallback
  activate CHIPDeviceManagerCallbacks
    deactivate CHIPDeviceManagerCallbacks
  deactivate ChipDeviceManager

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

| function | header | source | stub |
| -- | -- | -- | -- |
| emberAfAttributeReadAccessCallback| /src/app/util/generic-callbacks.h | examples/platform/esp32/common/CHIPDeviceManager.cpp | src/app/util/generic-callback_stubs.cpp |
| emberAfAttributeWriteAccessCallback| /src/app/util/generic-callbacks.h | examples/platform/esp32/common/CHIPDeviceManager.cpp | src/app/util/generic-callback_stubs.cpp |
| emberAfExternalAttributeReadCallback| /src/app/util/generic-callbacks.h | examples/platform/esp32/common/CHIPDeviceManager.cpp | src/app/util/generic-callback_stubs.cpp |
| emberAfExternalAttributeWriteCallback| /src/app/util/generic-callbacks.h | examples/platform/esp32/common/CHIPDeviceManager.cpp | src/app/util/generic-callback_stubs.cpp |
| MatterPreAttributeChangeCallback| /src/app/util/generic-callbacks.h | examples/platform/esp32/common/CHIPDeviceManager.cpp | src/app/util/generic-callback_stubs.cpp |
| MatterPostAttributeChangeCallback | /src/app/util/generic-callbacks.h | examples/platform/esp32/common/CHIPDeviceManager.cpp | src/app/util/generic-callback_stubs.cpp |


emberAfAttributeReadAccessCallback

emberAfAttributeWriteAccessCallback
emberAfExternalAttributeReadCallback


emberAfExternalAttributeWriteCallback

MatterPreAttributeChangeCallback
MatterPostAttributeChangeCallback