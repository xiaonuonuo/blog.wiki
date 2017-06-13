# Clover-config.plist.
Clover介绍 及 新版 config.plist 代码作用详解.


<td class="t_f" id="postmessage_876070">
论坛上面有几个介绍Clover不错的帖子,有些内容帖子不全,有些带有旧版本信息.(有旧版本信息的帖子特别可恶,让对Clover一点也没了解的新学习者,混乱思维)<br>
config.plist 代码作用详解 是以3.3版的设置助手为容易模板整理旧帖子出来的.<br>
<br>
PS:学习Clover只有短短的3天.,有错请指正,,,共同学习的说..(嗯 .最重要这个!!)<br>
PS2: Clover真的很强大啊,我用了2年的10.7.2打完Clover后,可以系统直接升级到10.9GM,而且DSDT都不用,默认配置就基本驱动所有硬件..........给力V5<br>
<br>
<br>
Clover 更新<br>
http://sourceforge.net/projects/cloverefiboot/files/Installer/<br>
<br>
<br>
Clover 专用设置软件(自动更新)<br>
CloverConfiguratorUpdate.pkg<br>
http://pan.baidu.com/s/13ONyC<br>
<br>
<br>
Clover EFI Tools 更新<br>
<br>
<br>
<br>
<br>
<br>
Clover 文件结构<br>
<br>
<br>
BOOT: <br>
ACPI: 存放DSDT.aml/SSDT.aml <br>
CLOVERIA32.efi: 使用传统模式加载32位clover的主启动文件<br>
CLOVERX64.efi: 使用传统模式加载64位clover的主启动文件 <br>
config.plist: clover配置文件，相当于变色龙的org.chameleon.boot.plist<br>
doc: clover的帮助文档 <br>
drivers32: 使用传统模式加载32位clover.efi所需的驱动 （需验证）<br>
drivers32UEFI:使用传统模式加载32位clover.efi在模拟uefi环境下所需的驱动&nbsp; &nbsp;<br>
drivers64: 使用传统模式加载64位clover.efi所需的驱动 （需验证）<br>
drivers64UFI: 使用传统模式加载64位clover.efi在模拟uefi环境下所需的驱动<br>
kexts: 使用kexts注入时，kext的存放位置<br>
misc: 使用clover环境下的截图，提取dsdt.aml/ssdt.aml的存放位置<br>
OEM: 分文件夹存放ACPI,config.plist等信息,及加载,实现单个U盘引导多个黑果平台<br>
ROM: 显卡rom存放位置<br>
themes: clover主题存放位置<br>
tools: EFI Shell存放位置,放置用于进入shell环境的.efi，不可用于引导OSX，但可运行一些.efi程序<br>
<br>
<br>
<br>
<br>
Clover 快捷键<br>
<br>
<br>
Esc&nbsp; &nbsp; 退出子菜单或刷新主菜单<br>
F1&nbsp; &nbsp; 显示帮助信息<br>
F2&nbsp; &nbsp; *保存preboot.log日志文件到/EFI/misc<br>
F4&nbsp; &nbsp; *保存原始DSDT到/EFI/ACPI/origin<br>
F5&nbsp; &nbsp; *保存初步修复的DSDT到/EFI/ACPI/origin<br>
F6&nbsp; &nbsp; *保存显卡Bios文件到/EFI/misc<br>
F10&nbsp; &nbsp; *保存屏幕截图到/EFI/misc&nbsp; &nbsp; <br>
F12&nbsp; &nbsp; 推出选中的（DVD）宗卷<br>
空格键&nbsp; &nbsp; 显示选定项的,子菜单项,的详细信息<br>
数字1-9&nbsp; &nbsp; 菜单快捷键<br>
A&nbsp; &nbsp; 关于菜单<br>
O&nbsp; &nbsp; 选项菜单<br>
R&nbsp; &nbsp; 重启<br>
U&nbsp; &nbsp; 关机<br>
<br>
<br>
启动顺序<br>
<br>
<br>
bios引导：<br>
BIOS-&gt;boot0-&gt;boot1-&gt;BOOT-&gt;CLOVERIA32.efi-&gt;Apple's boot.efi-&gt;mach_kernel<br>
BIOS-&gt;boot0-&gt;boot1-&gt;BOOT-&gt;CLOVERX64.efi-&gt;Apple's boot.efi-&gt;mach_kernel<br>
UEFI BOOT：<br>
UEFI BIOS-&gt;CLOVERX64.efi-&gt;Apple's boot.efi-&gt;mach_kernel<br>
<br>
<br>
ACPI<br>
<br>
DSDT<br>
DsdtName:&nbsp; &nbsp;&nbsp;&nbsp;dsdt.aml的名称<br>
Debug<br>
ReuseFFFF<br>
SuspendOverride<br>
SlpSsmiAtWake<br>
<br>
Fix Display&nbsp; &nbsp; 修复显卡代码&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;(Yes/No, default: Yes)<br>
Fix HPET&nbsp; &nbsp; 原生电源管理代码&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Add DTGP&nbsp; &nbsp; 添加DTGP代码&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Fix HDA&nbsp; &nbsp; 修复声卡代码&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;(Yes/No, default: Yes)<br>
Add MCHC&nbsp; &nbsp; 添加MCHC代码&nbsp; &nbsp; 尚不清楚其具体作用&nbsp; &nbsp;&nbsp;&nbsp;(Yes/No, default: No)<br>
Fix LAN&nbsp; &nbsp; 修复网卡代码&nbsp; &nbsp; 经测试可修改网卡为内建&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Fix Airport&nbsp; &nbsp; 修复Airport代码&nbsp; &nbsp; 无线网卡代码 (Yes/No, default: Yes)<br>
Fix shutdown&nbsp; &nbsp; 修复关机断电代码&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Fix USB&nbsp; &nbsp; 修复USB代码&nbsp; &nbsp; 包含EHCI代码（睡眠的关键）(Yes/No, default: Yes)<br>
Fix Firewire&nbsp; &nbsp; 修复1394火线代码&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Fix IDE&nbsp; &nbsp; 修复IDE代码&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;(Yes/No, default: No)<br>
Fix SATA&nbsp; &nbsp; 修复SATA代码&nbsp; &nbsp; 经测试可修复“硬盘图标显示为橙黄色”问题&nbsp; &nbsp; (Yes/No, default: No)<br>
Fake LPC&nbsp; &nbsp; (Yes/No, default: No)<br>
Fix SBUS&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Fix Darwin&nbsp; &nbsp; (Yes/No, default: Yes)<br>
Fix IPIC&nbsp; &nbsp; 修复IPIC&nbsp; &nbsp; 尚不清楚其具体作用&nbsp; &nbsp; (Yes/No, default: Yes)<br>
<br>
<br>
DropTables<br>
SSDT: 未知<br>
HPET: 未知<br>
ECDT: 未知<br>
BGRT: 未知<br>
MCFG: 未知<br>
DMAR: 未知<br>
APIC: 未知<br>
<br>
SSDT<br>
DoubleFirstState: (Yes/No, default: No) Ivy Bridge专用。ivy一般设为yes。依旧是cpu功耗有关。其他cpu可删。<br>
DropOem 获取内建SSDT表单。clover可以自动获取，当然ssdt可放到EFI/OEM//ACPI/patched.<br>
GenerateCStates: (Yes/No, default: No) 设为yes，开启c-state功能,修复启动时(ACPI_SMC_PlatformPlugin)<br>
GeneratePStates: (Yes/No, default: No) 设为yes，开启p-state功能<br>
<br>
PluginType值为0，则使用ACPI_SMC_PlatformPlugin；值为1时用X86PlatformPlugin（for ivy）<br>
PLimitDict: (Number, default: 0) 限制cpu频率。值0，1，2。0不开启。<br>
UnderVoltStep: (Number, default: 0) 限制CPU功率，只针对core2，对i系列CPU无效。可设为0，1，2。<br>
<br>
MinMultiplier设置最小变频数（？）<br>
MaxMultiplier设置最大变频数（？）<br>
<br>
XXXX<br>
PatchAPIC (Yes/No, default: No) Fix NMI in APIC table. 在ACPI表单中NMI丢失时，mac启动可能五国，启动是要用CPUS=1。所以这个可以起到这个作用。没有这个问题的可以忽略。<br>
smartUPS若启用，则在系统概述的”电源“项中"UPS已安装“显示为”是“。只起修饰作用<br>
<br>
Halt Enabler (Yes/No, default: No)<br>
<br>
ResetAddress: (should be: 0x64) Restart address<br>
ResetValue: (should be: 0xFE) Restart address<br>
(以上两个值可保留，可删。如果你重启的时候有问题（重启不断电？），可按照FACP.aml中值更改。<br>
获取该表单的最佳方法就是clover自带功能（按F2,呀，说啦好几遍啦"）。或用DarwinDumper勾选ACPI TABLE。这货DarwinDumper算是一个利器。)<br>
<br>
<br>
<br>
BOOT<br>
&nbsp; &nbsp; Boot<br>
&nbsp; &nbsp; <br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Timeout<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;5<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Arguments<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;npci=0x2000<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;DefaultVolume<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;MacHDD<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Log<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Fast<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;XMPDetection<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;-1<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Legacy<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;PBR<br>
&nbsp; &nbsp; <br>
<br>
Arguments<br>
verbose mode (-v)&nbsp; &nbsp; -V启动<br>
arch=i386&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;此参数不适用于10.8原生内核<br>
arch=x86_64<br>
slide=0&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;(Needed for 10.8)<br>
darkwake=0&nbsp; &nbsp; (for setting the "Deep sleep" mode in Lion/ML)：一些mac的机型有这个参数才能深度睡眠。<br>
npci=0x2000&nbsp; &nbsp;&nbsp;&nbsp;(PCI Configuration Fix)<br>
npci=0x3000&nbsp; &nbsp;&nbsp;&nbsp;(PCI Configuration Fix)<br>
dart=0 ：bios中开启VT-x/VT-d无法启动os 的可使用这个参数<br>
kemel<br>
Mkext<br>
<br>
DefaultBootVolume&nbsp; &nbsp; 默认启动分区.其值可以是分区卷标名,分区的uuid.<br>
FAT, hfs 可以直接用mac下显示的卷标名, ntfs 是clover引导界面显示的名称如Legacy HD*<br>
磁盘工具中信息项可以查看到uuid值(通用唯一标识), 分区详细信息 (preboot.log中可以查看到)<br>
Legacy&nbsp; &nbsp; 一般默认PBR<br>
XMPDetection&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;-1&nbsp; &nbsp; <br>
Log&nbsp; &nbsp; (Yes/No, default: No)&nbsp; &nbsp; 调试日志，默认不开启，开启影响clover加载速度、<br>
Fast&nbsp; &nbsp; (Yes/No, default: No) <br>
<br>
<br>
<br>
CPU<br>
<br>
FrequencyMHz设置CPU频率eg.3.3GHz -&gt; 3300<br>
BusSpeedkHz设置主频。eg.133MHz -&gt; 133330&nbsp;&nbsp;100MHz -&gt; 99790kHz<br>
Latency<br>
Type设置CPU类型，数值可百度。eg.core i3 -&gt;0x0901 <br>
QPI设置CPU的QPI,数值可百度。eg.i3 2120-&gt;5000<br>
C2&nbsp; &nbsp; 启用CPU的Turbo功能<br>
C4&nbsp; &nbsp; 启用CPU的Turbo功能<br>
C6&nbsp; &nbsp; 启用CPU的Turbo功能<br>
<br>
<br>
<br>
DEVICES (旧PCI板块)<br>
<br>
&nbsp; &nbsp; Devices<br>
&nbsp; &nbsp; <br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Inject<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Audio<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Inject<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;No<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;FakeID<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;ATI<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;IntelGFX<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;NVidia<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;SATA<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;WIFI<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;LAN<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;XHCI<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0x0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;USB<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Inject<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;FixOwnership<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;AddClockID<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp; <br>
&nbsp; &nbsp; SystemParameters<br>
&nbsp; &nbsp; <br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;InjectSystemID<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp; <br>
<br>
FakeID&nbsp; &nbsp; 设备ID<br>
Audio&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;(Yes/No, default: No)<br>
USB&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;USB修正 (Yes/No, default: Yes)<br>
&nbsp; &nbsp; Inject&nbsp; &nbsp; 使得usb键盘鼠标能唤醒os<br>
&nbsp; &nbsp; FixOwnership&nbsp; &nbsp; 修复USB所有权问题在UEFI模式引导时<br>
AddClockID&nbsp; &nbsp; 使得唤醒mac后，usb依旧正常工作<br>
LpcTune&nbsp; &nbsp; 似乎未达到预期目标，作用不知，应该是有关LPC注入<br>
<br>
<br>
<br>
DisableDrivers<br>
<br>
DisableDrivers<br>
&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;CsmVideoDxe<br>
&nbsp; &nbsp;&nbsp; &nbsp;VBoxExt4<br>
&nbsp;&nbsp;<br>
这个主要是禁止EFI驱动作用。应该是试图进入mac后消除EFI驱动的影响。有待测试。<br>
<br>
<br>
<br>
GUI<br>
<br>
&nbsp; &nbsp; GUI<br>
&nbsp; &nbsp; <br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Hide<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Windows<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;\EFI\BOOT\BOOTX64.EFI<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Language<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;zh_CN:0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Mouse<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Enabled<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Speed<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;0<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Scan<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Entries<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Legacy<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Tool<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;TextOnly<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Theme<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;bluemac<br>
&nbsp; &nbsp; <br>
<br>
Language 设置clover的界面语言<br>
Hide&nbsp; &nbsp; 隐藏的分区<br>
Theme&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;clover的主题<br>
<br>
<br>
<br>
Craphics<br>
<br>
DualLink&nbsp; &nbsp; 0为关闭，1为启用。这个值开启可以解决某些高分屏花屏，黑边的问题。但某些卡必须设为0，否则进入mac可能见到4个桌面。（见到四个桌面当然也不一定是这个原因）<br>
FBName&nbsp; &nbsp; FBname就是变色龙中ati config值,其值要和你修改FB使用参数对应<br>
NVCAP&nbsp; &nbsp; display-cfg,N卡特有信息的.<br>
VRAM&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;设置显卡的显存 eg.512MB-&gt;512<br>
VideoPorts&nbsp; &nbsp; 定义了显卡的输出端口<br>
Display-cfg&nbsp; &nbsp; 设置显卡的display-cfg数值<br>
ig-platform-id&nbsp; &nbsp; 是特为hd4000或hd2500准备的<br>
<br>
LoadVBios&nbsp; &nbsp; 使用提取的显卡rom，应该同chameleon。不过对于A卡移动版这个值可能要开启。A卡特有信息<br>
PatchVBios&nbsp; &nbsp; 启用对开机扁平苹果logo的修复 默认NO<br>
InjectEDID&nbsp; &nbsp; 注入自定的EDID<br>
Injectintel&nbsp; &nbsp; 启用显卡自动识别功能&nbsp; &nbsp; (Yes/No, default: Yes)<br>
InjectATI&nbsp; &nbsp; 启用显卡自动识别功能&nbsp; &nbsp; (Yes/No, default: No)<br>
InjectNVidia&nbsp; &nbsp; 启用显卡自动识别功能&nbsp; &nbsp; (Yes/No, default: No)<br>
<br>
<br>
<br>
KernelAndKextPatches<br>
<br>
AppleRTC启用修复AppleRTC.kext重置bios功能 (Yes/No, default: Yes)<br>
AsusAICPUPM启用修复AICPM无法加载的问题 (Yes/No, default: Yes)<br>
Debug启用debug&nbsp; &nbsp; (Yes/No, default: No)<br>
KernelCpu启用修复内核不支持的CPU的功能 如Atom, Pentium 4 (Yes/No, default: No)<br>
KernelLapic：在v1731版本后加入 LAPIC kernel panic for HP notebook修复功能。使得hp笔记本启动无需输入cpu=1的启动参数。<br>
<br>
ATIConnectorsController&nbsp; &nbsp; 定义要修改的驱动名字，规则如下：<br>
6系列的Connectors就要在ATIConnectorsController定义6000<br>
7系列的Connectors就要在ATIConnectorsController定义7000<br>
5系列的Connectors就要在ATIConnectorsController定义5000<br>
<br>
ATIConnectorsData&nbsp; &nbsp; 定义要修改的原始数据<br>
ATIConnectorsPatch&nbsp; &nbsp; 为修改后适合你的显卡的参数<br>
<br>
KextsToPatch<br>
KextsToPatch<br>
0<br>
<br>
&nbsp;&nbsp;Name<br>
&nbsp;&nbsp;VoodooHDA<br>
&nbsp;&nbsp;Find<br>
&nbsp;&nbsp;SGVhZHBob25lcwA=<br>
&nbsp;&nbsp;Replace<br>
&nbsp;&nbsp;VGVsZXBob25lcwA=<br>
<br>
<br>
<br>
<br>
<br>
RtVariables<br>
&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp; RtVariables<br>
&nbsp; &nbsp; <br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;MountEFI<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;LogLineCount<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;3000<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;LogEveryBoot<br>
&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;10<br>
&nbsp; &nbsp; <br>
<br>
<br>
LogEveryBoot启用每次启动的纪录<br>
LogLineCount日志文件的总行数<br>
MountEFI开机加载efi分区<br>
ROM&nbsp; &nbsp; 参数值为十二位十六进制。这个参数一般会从smbios中获取。一般不管。此项设置有关网卡的mac地址。既反映此值可随机。<br>
MLB：和主板 serial number相关，17位数。其设置无别规则。最好的设置是sm+五个随机数，12位系列号加5个数随你选择。在以前可解决imessage登入后重启退出无法再次登入的的问题。现在加这个不知道有什么特别的意思。<br>
<br>
<br>
SMBIOS<br>
<br>
默认不设置,clover,它会自动设置认为合适你电脑配置的机型信息.如果你要设置特定的机型信息.<br>
<br>
BiosReleaseDatebios发布日期&nbsp; &nbsp; 02/29/08<br>
BiosVendorbios提供商&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Apple Computer, Inc.<br>
BiosVersion&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; MP31.88Z.006C.B05.0802291410<br>
Board-ID&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; Mac-F42C88C8<br>
BoardManufacturer主板提供商&nbsp; &nbsp; Apple Computer, Inc.<br>
BoardSerialNumber设置处理器托架的序列号<br>
BoardType&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 11<br>
BoardVersion&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 1.0<br>
ChassisManufacturer机箱提供商&nbsp; &nbsp; Apple Computer, Inc.<br>
ChassisAssetTag&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;Pro-Enclosure<br>
ChassisType&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 6<br>
Family&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; Mac Pro<br>
Manufacturer整机制造商&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;Apple Computer, Inc.<br>
ProductName&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; MacPro3,1<br>
SerialNumber&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 4H629LYAU9C<br>
SmUUID格式应为00000000-0000-1000-8000-xxxxxxxxxxxx“xxxxxxxxxxxx”为你的网卡MAC值<br>
Version&nbsp; &nbsp; 应为1.0<br>
<br>
Mobile若为移动平台，请设为yes<br>
Trust&nbsp; &nbsp; 和内置定义的smbios table挂钩,如果你的内存侦测存在问题请设置为NO试试<br>
<br>
Memory<br>
Channels&nbsp; &nbsp; 为通道数。一般旧主板是双通道，即数值为2<br>
SlotCount&nbsp; &nbsp; 插槽数，最大可支持24个插槽。<br>
Size：&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 内存大小。通用有：512，1024，2048，4096.可整型，可字符型<br>
Frequency：&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;内存频率。常用800，1300，1600<br>
Type:&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 插槽位置，值可为整型，也可字符型.值0"24.Type：内存条类型，有DDR2,DDR3,DDR<br>
Vendor：&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;制造商，如Corsair<br>
<br>
<br>
<br>
SystemParameters<br>
 <br>
SystemParameters<br>
&nbsp;&nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;BacklightLevel&nbsp; &nbsp; //笔记本背景亮度调节,0xFFFF是最亮的,默认值0x0501,台式机可忽略<br>
&nbsp; &nbsp;&nbsp; &nbsp;0xffff<br>
&nbsp; &nbsp;&nbsp; &nbsp;CustomUUID&nbsp; &nbsp; //定制系统信息中的硬件UUID<br>
&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;InjectKexts&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;//启用自动注入UUID功能 注:可能导致每次开机的UUID千变万化<br>
&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp; &nbsp;&nbsp; &nbsp;InjectSystemID<br>
&nbsp; &nbsp;&nbsp; &nbsp;<br>
&nbsp;&nbsp;<br>
 <br>
果斷收藏<br>
 <br>
有点乱，看懂了一部分<br>
 <br>
找时间看看<br>
 <br>
neycwby09 发表于 2013-10-12 17:26 <br>
找时间看看<br>
格式,复制过来有点乱..打开设置助手.对着就OK了"<br>
 <br>
還蠻詳細的<br>
謝謝分享<br>
 <br>
太深奥了啊，本来英文就不咋滴，还弄这么一堆啊，不过感谢楼主的辛苦整理，先慢慢看<br>
 <br>
支持楼主<br>
 <br>
收藏了，对我这种新手来说很详细。<br>
 <br>
楼主…可否请教此详解以何版本为合适？<br>
因 clover 更新太快，很多参数变化太大，以至不敢跟进仍以 1928 为主～<br>
另…可有 config.plist 以供参考？<br>
 <br>
真是厲害......我到現在還搞不懂clover..........<br>
目前可以用U盤引10.9安裝，但U盤不能引導硬盤10.9<br>
我用的是U盤安裝10.9方式(clover及10.9都在一個U盤內)....<br>
炯<br>
 <br>
对新手不错！<br>
 <br>
neycwby09 发表于 2013-10-12 17:26 <br>
找时间看看<br>
<br>
优秀主题可以适当予以加分，高亮"<br>
 <br>
p.H 发表于 2013-10-12 19:41 优秀主题可以适当予以加分，高亮"看了一下现在clover的帖子貌似较多。 实际上还是应该等clover稳定一点然后写教学贴。不过其实改来改去都是大同小异看看config和code就知道。 不过开发者略坑。很多参数都没怎么提到。好吧我不折腾。<br>
表示我又抱怨大神了。<br>
 <br>
a455157528 发表于 2013-10-12 20:01 <br>
看了一下现在clover的帖子貌似较多。 实际上还是应该等clover稳定一点然后写教学贴。不过其实改来改去都是 ...<br>
-0-<br>
<br>
确实没有必要一直更新 0-0<br>
除非Clover引导你的系统确实是各种问题0-0<br>
 <br>
很佩服，但是真心看不懂"<br>
 <br>
开始从变色龙————》四叶草<br>
 <br>
看似很乱，慢慢看吧<br>
 <br>
准备升级BIOS来支持UEFI启动了<br>
 <br>
云里雾里；工具没有啊？</td>
