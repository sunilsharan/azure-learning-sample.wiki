Azure Blob Storage is a storage service that Microsoft Azure provides. Information are store into digital form, the digital forms or file Small or massive in size. Suppose, a recruiting organization wants to store candidate resume and streaming service provider wants to store media file. Both has different set of storage need. All files stores in Azure Blob Storage are accessible over http. 

Azure Blob Storage provide way to store files on Cloud System and access from anywhere. However, there is a case every person may or may not be so technical and may not be comfortable with Azure generic User Interface to get or update file. 

In this example, I am going to user Microsoft.Azure.Blobs package of .NET core to connect to Azure Storage service from custom application. The custom application I am going to talk about perform following operation
1. Upload Image file to Blob Storage
2. Fetch file from storage and display 

**Prerequisite**
1. Azure Storage Emulator
2. Visual Studio 2019
3. .NET Core 3.0
4. Azure SDK

[Source Code](https://github.com/sunilsharan/azure-learning-sample/tree/master/blob-storage/Blob.Image.API)

Source code has two component API and Application. API provides intermediate layer which exposes simplified method for Application to Upload and List images

API 

Fist thing first, declaring connection string to connect to Azure Blob Storage. The connection string is composition of following 
1. AccountName: this would be Azure account name, for local emulator the account name would be **devstoreaccount1**
2. AccountKey: Haskey for securing data
3. DefaultEndPointProtocol: Communication protocol, for local emulator it would http
4. BobEndpoint: Url of the blob storage (for local emularot http://127.0.0.1:1001/devstoreaccount1"












