# tensorflow的php扩展 #

1. 无结构体类型
        
        TF_Status
        TF_Tensor
        TF_Graph
        TF_OperationDescription
        TF_Operation
        TF_ImportGraphDefOptions
        TF_Session
        TF_DeprecatedSession
        TF_Library

2. 枚举类型

        TF_DataType
        TF_Code
        TF_AttrType

3. 结构类型

        TF_Buffer
        TF_Input
        TF_AttrMetadata
        TF_Output

4. 函数说明
以下描述中提及到的对象，均可以理解成 (void*) ，无需理解内部结构，仅需要了解其存在即可。


* 新建状态对象

> TF_Status* TF_NewStatus();

* 回收状态对象

> void TF_DeleteStatus(TF_Status*)

* 设定状态信息,清除之前的状态可以使用: TF_SetStatus(s, TF_OK, "");

> void TF_SetStatus(TF_Status* s, TF_Code code, const char* msg);

* 取得状态码 

> TF_Code TF_GetCode(const TF_Status* s);

* 取得信息

> const char* TF_Message(const TF_Status* s);