# Win32k-Callback-Corruption-LPE
Win32k Window Class Extra Bytes Race Condition Privilege Escalation (cve_2021_1732)
Vulnerability Class	Win32k Kernel Callback Corruption
Attack Technique	KernelCallbackTable entry patching + NtUserConsoleControl abuse
Primitive	Arbitrary window extra bytes overwrite → Kernel read/write
Target	win32kfull.sys / win32kbase.sys
Trigger Mechanism	Window creation callback + console control manipulation
