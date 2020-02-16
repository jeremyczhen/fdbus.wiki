Serialization is the procedure of streamlizing data structure of specific programming language for transportation via wire or storage in disk. Deserialization is the reverse of serialization: it accepts streams from wire or disk and recover it as data structure of specific programming language.

Serialization and deserialization are tedious and error-pron tasks. The following style of code can be seen everywhere in Android:

/****************************** Serialization *************************************/

    virtual status_t enableDisable(int handle, bool enabled, nsecs_t samplingPeriodNs,
                                   nsecs_t maxBatchReportLatencyNs, int reservedFlags)
    {
        Parcel data, reply;
        data.writeInterfaceToken(ISensorEventConnection::getInterfaceDescriptor());
        data.writeInt32(handle);
        data.writeInt32(enabled);
        data.writeInt64(samplingPeriodNs);
        data.writeInt64(maxBatchReportLatencyNs);
        data.writeInt32(reservedFlags);
        remote()->transact(ENABLE_DISABLE, data, &reply);
        return reply.readInt32();
    }

/****************************** Deserialization *************************************/

status_t BnSensorEventConnection::onTransact(
    uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags)
{
...
        case ENABLE_DISABLE: {
            CHECK_INTERFACE(ISensorEventConnection, data, reply);
            int handle = data.readInt32();
            int enabled = data.readInt32();
            nsecs_t samplingPeriodNs = data.readInt64();
            nsecs_t maxBatchReportLatencyNs = data.readInt64();
            int reservedFlags = data.readInt32();
            status_t result = enableDisable(handle, enabled, samplingPeriodNs,
                                            maxBatchReportLatencyNs, reservedFlags);
            reply->writeInt32(result);
            return NO_ERROR;
        }
}

First it takes lots of efforts to code then line by line if there are lots of members to be serialized. Complex data structure such as recursive structure or structure array worsen the case: you have to walk into each embedded structures or iterate through all structures to serialize the whole message. Second the procedure of serialization and deserialization should exactly match each other or fail might happen, including the order of members and type of each member. Third it is not self-interpretation and not suitable for presentation or documentation. Last the code is written in C++, not able to translate to other programming language automatically.

As a result IDL (Interface Description Language) is introduced which uses a descriptive format to define interface spec and generate source code for multiple programming language (called language binding) to alleviate programmers from boring serdes (serialization/deserialization). An example is AIDL, which is used by Android to define interface spec in generic format and generate source code for C++ and Java. There are a variety of IDL each with its own format and language-binding.

Like other IPC, FDBus also expect serdes of message for transmission over socket wire. A build-in light weight (simple) serdes is used for message exchange between FDBus internal services (name_server, host_server...). It can also be adopted by user services as a shortcut for interface definition. However, FDBus is not bound with specific serdes. It supports customization of serdes so that your favorate method such as protocol buffer or JSON can be of choise. This article takes the build-in serdes and protocol buffer as example for usage of serdes in FDBus.

build-in serdes
The build-in serdes is provided along with FDBus library. It is so light weight that no language other than C++ is supported, nor IDL for interface definition. The advantage is easy to use as well as can satisfy most use cases. It support most basic scalar types, array of scalar type, complex type and array of complex type.

Scalar types

The following scalar types are supported so far:
(u)int_(8|16|32|64)_t
bool
const char *
std::string

For array of scalar types, template CFdbScalarArray<scalar_T> is introduced, which hold any number of data of scalar type for serialization or deserialization. The following is an example of serdes of scalar types:
Serialization of scalar types:

/****************************** Deserialization *************************************/

 #include <common_base/fdbus.h>
 /* fill up data1, data2, data3, ... */
 uint8_t *serialize_data(int32_t data1, uint16_t data2, const std::string &data3, const CFdbScalarArray<int64_t> &data4, const CFdbScalarArray<std::string> &data5, uint32_t *size)
 {
     CFdbSimpleSerializer serializer;
     serializer << data1 << data2 << data3 << data4 << data5; // serialize all scalar types
     uint32_t data_size = serializer.bufferSize(); // get size of serialized data
     uint8_t *data = (uint8_t *)malloc(data_size);
     serializer.toBuffer(data, data_size); // copy serialized data to buffer
     *size = data_size;
     return data;
  }

Deserialization of scalar types:

#include <common_base/fdbus.h>

bool deserialize_data(int32_t &data1, uint16_t data2, std::string &data3, CFdbScalarArray<int64_t> &data4, CFdbScalarArray<std::string> &data5, const uint8_t *buffer, uint32_t size)
{
    CFdbSimpleDeserializer deserializer(buffer, size);
    deserializer >> data1 >> data2 >> data3 >> data4 >> data5; // deserialize all scalar types
    return deserializer.error(); // return status during deserialization
}

Complex types
Data structure that can be serialized or deserialized is called parcelable structure. Complex type provides a mechanism to build up parcelable structure in a recursive way: a parcelable structure is composed of members of scalar, parcelable structure or array of both. It looks like you send a message with complex data structure at one side and reconstruct it at other side. Array of complex type can be defined with CFdbComplexArray<complex_T>. The following example shows how to define a single complex type and an array of it:

#include <common_base/fdbus.h>
