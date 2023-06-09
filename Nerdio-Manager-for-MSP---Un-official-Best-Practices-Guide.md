Welcome to the Nerdio Manager for MSP - Un-official Best Practices Guide. I will take you through step by step through setting up an AVD environment using Nerdio Manager for MSP and at each step, I will show you all the options to consider.

# Initial Setup After Install

### Whitelabel Nerdio Manager

Select your company colors and upload your logo, change your application name.
![image](https://github.com/tonycaidotcom/nmm/assets/66525049/94249bef-e2b2-43b9-9df0-86898bf6c345)

Add Global FSLogix Profiles Storage

![image](https://github.com/tonycaidotcom/nmm/assets/66525049/66879905-f407-4ee9-9c2b-c8769ceca451)

### Global FSLogix Profiles

These are the options I use for a problem free FSLogix configuration (VM DC and AADDS Only)

> "DeleteLocalProfileWhenVHDShouldApply"=dword:1

> "PreventLoginWithFailure"=dword:1

> "PreventLoginWithTempProfile"=dword:1

> "VolumeType"=string:"vhdx"

> "FlipFlopProfileDirectoryName"=dword:1

> "SizeinMBs"=dword:30000

> "IsDynamic"=dword:1


![image](https://github.com/tonycaidotcom/nmm/assets/66525049/5a467881-8b89-4c15-852e-ca2ae917dd6e)


These options are for Azure AD Join and using Azure Files Premium

> "DeleteLocalProfileWhenVHDShouldApply"=dword:1

> "PreventLoginWithFailure"=dword:1

> "PreventLoginWithTempProfile"=dword:1

> "VolumeType"=string:"vhdx"

> "FlipFlopProfileDirectoryName"=dword:1

> "AccessNetworkAsComputerObject"=dword:1

> "SizeinMBs"=dword:30000

> "IsDynamic"=dword:1

![image](https://github.com/tonycaidotcom/nmm/assets/66525049/78f24254-6901-454c-a844-36820fb88fd0)


# CUSTOMER LAYER