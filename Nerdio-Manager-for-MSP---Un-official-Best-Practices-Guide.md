Welcome to the Nerdio Manager for MSP - Un-official Best Practices Guide. I will take you through step by step through setting up an AVD environment using Nerdio Manager for MSP and at each step, I will show you all the options to consider.

# MSP LAYER
### Global FSLogix Profiles

These are the options I use for a problem free FSLogix configuration (VM DC and AADDS Only)

> "DeleteLocalProfileWhenVHDShouldApply"=dword:1

> "PreventLoginWithFailure"=dword:1

> "PreventLoginWithTempProfile"=dword:1

> "VolumeType"=string:"vhdx"

> "FlipFlopProfileDirectoryName"=dword:1

> "SizeinMBs"=dword:30000

> "IsDynamic"=dword:1


These options are for Azure AD Join and using Azure Files Premium

> "DeleteLocalProfileWhenVHDShouldApply"=dword:1

> "PreventLoginWithFailure"=dword:1

> "PreventLoginWithTempProfile"=dword:1

> "VolumeType"=string:"vhdx"

> "FlipFlopProfileDirectoryName"=dword:1

> "AccessNetworkAsComputerObject"=dword:1

> "SizeinMBs"=dword:30000

> "IsDynamic"=dword:1


# CUSTOMER LAYER