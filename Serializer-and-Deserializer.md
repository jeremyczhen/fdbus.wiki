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

FDBus, being 