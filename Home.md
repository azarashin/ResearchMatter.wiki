Welcome to the ResearchMatter wiki!

src/app/docs/README.md にZCL に関する記述有り。
公式にはpostAttributeChangeCallback を使用するのが正しいようだ。

なお、これはコマンドが送られた時に呼び出されるのではなく、属性が更新された時に呼び出されるもの。
PostAttributeChangeCallback の引数にAttributeId があるので、これを参照して属性値の更新をチェックする。

PostAttributeChangeCallback を含むクラスCHIPDeviceManagerCallbacks のインスタンスはCHIPDeviceManager クラスのInit メソッドで渡す。

```cpp
    static CHIPDeviceManager & GetInstance()
    {
        static CHIPDeviceManager instance;
        return instance;
    }
```

とあるので、CHIPDeviceManager::GetInstance() でCHIPDeviceManager クラスのインスタンスを参照してInit を呼び出し、コールバック先を登録する。

![image](https://github.com/azarashin/ResearchMatter/assets/5141615/800d27b8-cbb0-4ce0-a594-cfe5e6ab79e7)

PostAttributeChangeCallback を呼び出しているのは, ESP32 の場合の呼び出し元はここ(MatterPostAttributeChangeCallback)。

examples/platform/esp32/common/ChipDeviceManager.h:
```cpp
void MatterPostAttributeChangeCallback(const chip::app::ConcreteAttributePath & path, uint8_t type, uint16_t size, uint8_t * value)
{
    TaskHandle_t task = xTaskGetCurrentTaskHandle();
    const char * name = pcTaskGetName(task);
    if (strcmp(name, "CHIP"))
    {
        ESP_LOGE("all-clusters-app", "Attribute changed on non-Matter task '%s'\n", name);
    }

    chip::DeviceManager::CHIPDeviceManagerCallbacks * cb =
        chip::DeviceManager::CHIPDeviceManager::GetInstance().GetCHIPDeviceManagerCallbacks();
    if (cb != nullptr)
    {
        cb->PostAttributeChangeCallback(path.mEndpointId, path.mClusterId, path.mAttributeId, type, size, value);
    }
}

```

元のクラスはこうなってる。

examples/platform/esp32/common/ChipDeviceManager.h:
```cpp
class DLL_EXPORT CHIPDeviceManagerCallbacks
{
public:
    /**
     * @brief
     *   Called when CHIP Device events (PublicEventTypes) are triggered.
     *
     * @param event   ChipDeviceEvent that occurred
     * @param arg     arguments specific to the event, if any
     */
    virtual void DeviceEventCallback(const chip::DeviceLayer::ChipDeviceEvent * event, intptr_t arg);

    /**
     * @brief
     *   Called after an attribute has been changed
     *
     * @param endpoint           endpoint id
     * @param clusterID          cluster id
     * @param attributeId        attribute id that was changed
     * @param manufacturerCode   manufacturer code
     * @param type               attribute type
     * @param size               size of the attribute
     * @param value              pointer to the new value
     */
    virtual void PostAttributeChangeCallback(chip::EndpointId endpoint, chip::ClusterId clusterId, chip::AttributeId attributeId,
                                             uint8_t type, uint16_t size, uint8_t * value)
    {}
    virtual ~CHIPDeviceManagerCallbacks() {}
};

```


CHIPDeviceManagerCallbacks の継承クラスをチップごとに定義して、その中でPostAttributeChangeCallback を定義してる.
ESP32 の場合は下記のようにAppDeviceCallbacks が定義されている。


examples/all-clusters-app/esp32/main/main.cpp:
```cpp
static AppDeviceCallbacks EchoCallbacks;
static AppDeviceCallbacksDelegate sAppDeviceCallbacksDelegate;

...

extern "C" void app_main()
{

...


    CHIPDeviceManager & deviceMgr = CHIPDeviceManager::GetInstance();
    CHIP_ERROR error              = deviceMgr.Init(&EchoCallbacks);

...



```

AppDeviceCallbacks の定義場所は下記。

examples/all-clusters-app/esp32/main/include/DeviceCallbacks.h
```cpp
class AppDeviceCallbacks : public CommonDeviceCallbacks
{
public:
    virtual void PostAttributeChangeCallback(chip::EndpointId endpointId, chip::ClusterId clusterId, chip::AttributeId attributeId,
                                             uint8_t type, uint16_t size, uint8_t * value);

private:
    void OnOnOffPostAttributeChangeCallback(chip::EndpointId endpointId, chip::AttributeId attributeId, uint8_t * value);
    void OnLevelControlAttributeChangeCallback(chip::EndpointId endpointId, chip::AttributeId attributeId, uint8_t * value);
#if CONFIG_DEVICE_TYPE_ESP32_C3_DEVKITM
    void OnColorControlAttributeChangeCallback(chip::EndpointId endpointId, chip::AttributeId attributeId, uint8_t * value);
#endif
    void OnIdentifyPostAttributeChangeCallback(chip::EndpointId endpointId, chip::AttributeId attributeId, uint16_t size,
                                               uint8_t * value);
    bool mEndpointOnOffState[2];
};

```

examples/platform/esp32/common/CommonDeviceCallback.h
```cpp
class CommonDeviceCallbacks : public chip::DeviceManager::CHIPDeviceManagerCallbacks
{
public:
    virtual void DeviceEventCallback(const chip::DeviceLayer::ChipDeviceEvent * event, intptr_t arg);

private:
    void OnInternetConnectivityChange(const chip::DeviceLayer::ChipDeviceEvent * event);
};

class DeviceCallbacksDelegate
{
public:
    static DeviceCallbacksDelegate & Instance()
    {
        static DeviceCallbacksDelegate instance;
        return instance;
    }
    virtual void OnIPv4ConnectivityEstablished() {}
    virtual void OnIPv4ConnectivityLost() {}
    virtual void OnDnssdInitialized() {}
    DeviceCallbacksDelegate * mDelegate = nullptr;
    void SetAppDelegate(DeviceCallbacksDelegate * delegate) { mDelegate = delegate; }
    DeviceCallbacksDelegate * GetAppDelegate() { return mDelegate; }
};


```


```cpp

Status emAfWriteAttribute(EndpointId endpoint, ClusterId cluster, AttributeId attributeID, uint8_t * data,
                          EmberAfAttributeType dataType, bool overrideReadOnlyAndDataType)
{

...

    MatterReportingAttributeChangeCallback(endpoint, cluster, attributeID);

    // Post write attribute callback for all attributes changes, regardless
    // of cluster.
    MatterPostAttributeChangeCallback(attributePath, dataType, emberAfAttributeSize(metadata), data);

    // Post-write attribute callback specific
    // to the cluster that the attribute lives in.
    emAfClusterAttributeChangedCallback(attributePath);

    return Status::Success;
}

```

# コマンド受理の仕組み

下記のクラスを継承させるっぽい。

src/app/util/MatterCallbacks.h

```cpp
class DataModelCallbacks
{
public:
    enum class OperationType
    {
        Read,
        Write
    };

    enum class OperationOrder
    {
        Pre,
        Post
    };

    virtual ~DataModelCallbacks() = default;

    /// This callback is called on attribute operations:
    /// - for reads and writes
    /// - both before and after attribute read/writes
    ///
    /// NOTE: PostRead is only called on read success.
    virtual void AttributeOperation(OperationType operation, OperationOrder order, const chip::app::ConcreteAttributePath & path) {}

    /// This callback is called once for every command dispatch, before the dispatch is actually
    /// done towards the receiver.
    ///
    /// This method is called once for every CommandDataIB (i.e. it may be called several times
    /// in the case of batch invoke, where a single `InvokeRequestMessage` may contain several
    /// CommandDataIB entries).
    ///
    /// Returning an error here will prevent the command to be dispatched further
    virtual CHIP_ERROR PreCommandReceived(const chip::app::ConcreteCommandPath & commandPath,
                                          const chip::Access::SubjectDescriptor & subjectDescriptor)
    {
        return CHIP_NO_ERROR;
    }

    /// This callback is called once for every command dispatch, after the dispatch is actually
    /// done towards the receiver.
    ///
    /// This method is called once for every CommandDataIB (i.e. it may be called several times
    /// in the case of batch invoke, where a single `InvokeRequestMessage` may contain several
    /// CommandDataIB entries).
    virtual void PostCommandReceived(const chip::app::ConcreteCommandPath & commandPath,
                                     const chip::Access::SubjectDescriptor & subjectDescriptor)
    {}

    static DataModelCallbacks * GetInstance();
    static DataModelCallbacks * SetInstance(DataModelCallbacks * newInstance);
};

```

実際の継承クラスとそのインスタンスの組み込みは下記。

examples/placeholder/linux/main.cpp:

```cpp
#include "AppMain.h"
#include "AppOptions.h"
#include "InteractiveServer.h"

#include <app/util/MatterCallbacks.h>

namespace {
class InteractiveServerRedirectCallbacks : public chip::DataModelCallbacks
{
public:
    void AttributeOperation(OperationType operation, OperationOrder order, const chip::app::ConcreteAttributePath & path) override
    {
        if (order != OperationOrder::Post)
        {
            return;
        }

        // TODO: is there any value in checking the return of read/write attributes?
        //       they seem to only return true/false based on isRead (i.e. commissioning complete)
        switch (operation)
        {
        case OperationType::Read:
            (void) InteractiveServer::GetInstance().ReadAttribute(path);
            break;
        case OperationType::Write:
            (void) InteractiveServer::GetInstance().WriteAttribute(path);
            break;
        }
    }

    void PostCommandReceived(const chip::app::ConcreteCommandPath & commandPath,
                             const chip::Access::SubjectDescriptor & subjectDescriptor) override
    {
        (void) InteractiveServer::GetInstance().Command(commandPath);
    }
};

InteractiveServerRedirectCallbacks gDmCallbacks;

} // namespace

void ApplicationInit() {}

void ApplicationShutdown() {}

int main(int argc, char * argv[])
{
    VerifyOrDie(ChipLinuxAppInit(argc, argv, AppOptions::GetOptions()) == 0);

    LinuxDeviceOptions::GetInstance().dacProvider = AppOptions::GetDACProvider();

    auto & server = InteractiveServer::GetInstance();
    if (AppOptions::GetInteractiveMode())
    {
        server.Run(AppOptions::GetInteractiveModePort());
    }

    chip::DataModelCallbacks::SetInstance(&gDmCallbacks);
    ChipLinuxAppMainLoop();

    return 0;
}

```
