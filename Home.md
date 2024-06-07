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

PostAttributeChangeCallback を呼び出しているのは.../ameba/main/CHIPDeviceManager.cpp である。このファイルは何のためのもの？

![image](https://github.com/azarashin/ResearchMatter/assets/5141615/21447d60-6bbc-4864-a560-5124b856b50f)

ESP32 の場合の呼び出し元はここ？

![image](https://github.com/azarashin/ResearchMatter/assets/5141615/1f04ac84-9e1f-473f-9ac6-95fc7dbd5330)

元のクラスはこうなってる。

examples/platform/esp32/common/ChipDeviceManager.h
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

![image](https://github.com/azarashin/ResearchMatter/assets/5141615/d03316d5-ff4d-4bca-88f4-9a9f09a9bc7e)

CHIPDeviceManagerCallbacks の継承クラスをチップごとに定義して、その中でPostAttributeChangeCallback を定義してる？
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
