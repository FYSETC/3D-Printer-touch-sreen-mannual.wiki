# Splash screen
1. When the machine is on power and the main board is connected to the screen well,it will enter the boot screen.

![Splash screen](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/72.bmp)

* When the main board is not normal or the connection is bad, it will not enter the boot screen, and it is always black screen.
2. After the startup screen finishes, touch the screen to enter the operation interface as shown below：

![Main interface](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/74%E4%B8%BB%E7%95%8C%E9%9D%A2.bmp)

# Tools
1. The first time you use this device, you need to check the motor, nozzle, hot bed, fan, limit switch and other components are working, click on the main interface of the tool, enter the tool interface, there are many useful tools to help check the function of the device , Tool interface as shown below：

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%B7%A5%E5%85%B7%E9%A1%B5.bmp)

2. First manually move the machine's nozzle to the print platform (hot bed) in the center, to prevent the movement, the nozzle hit the edge, and then click on the tool interface motor movement button to enter the mobile motor interface.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%B7%A5%E5%85%B7%E9%A1%B5-%E7%94%B5%E6%9C%BA%E7%A7%BB%E5%8A%A8.bmp)

3. Right area choose the distance of each move and the speed of move, then click the move button on the left to observe whether the movement of the motor is consistent with the on-screen instructions. If the direction is opposite, you need to change the motor's line order so that the direction is correct. In addition, the user presses the limit switch to observe whether the icon of the limit switch on the screen turns red. If there is no change of color, it indicates that the limit switch has no effect. In this case, check whether the limit switch circuit and the limit switch are themselves Damage, check the limit switch is not connected correctly; if discolored, measuring the distance of each move is correct.
4. When the limit switch is normal, the movement distance is correct and the movement direction is correct, click the Back button to return to the tool page, click each reset button to reset the machine and observe whether the reset is normal.
5. Click the fan switch to see if the fan can be turned on.
6. If there is a BL_TOUCH or other controllable sensor, click the Servo icon to see if it can control its movement.
7.Click the PID adjustment icon, enter the PID adjustment interface, here provides manual adjustment PID and automatic PID function, if just started using the machine, it is recommended to use automatic PID adjustment.
* To adjust the PID, you must first set the target temperature of heating. Click on the icon just above that similar calculator, enter the target temperature, it is recommended between 200 ~ 220.
* Click the automatic PID adjustment icon, the machine will automatically adjust the status of the PID, the on-screen PID adjustment button will change, here need to wait for a certain period of time, when the interface PID adjustment animation stopped, and the PID value has been updated, it means the adjustment has been completed, click Save Parameters to make the current PID available to this machine.

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%B7%A5%E5%85%B7%E9%A1%B5-PID%E8%B0%83%E8%8A%82.bmp)

# 三、打印
1. 点击返回，回到主界面，点击SD卡打印，进入SD卡文件列表界面

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000SD%E5%8D%A1%E7%95%8C%E9%9D%A2.bmp)

* 当主板没有插入SD卡或者SD卡不良时，无法进入此界面
* 当SD卡中没有打印文件(gcode文件)时，文件列表不显示任何内容

2. 利用上一页下一页进行文件翻页，查看更多文件，点击列表上任何一个文件，会开始打印此文件，并进入打印界面
* 如果当前正在打印一个文件，而点这个文件，此时，设备会放弃之前打的文件，新打这个文件
* 如果当前正在打印一个文件，可以点击打印状态按钮，进入打印界面

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E6%89%93%E5%8D%B0%E7%95%8C%E9%9D%A2.bmp)

3. 打印界面可以观察到各种打印信息，其中右侧为控制按钮，可以停止打印，暂停打印，继续打印等
* 当不小心触到停止打印时，也不会立即停止打印，会弹一个对话框提示是否要真的停止打印，此时选择否，即可返回正常打印界面。

4.打印界面的上方有一个调整按钮，点击进入调整界面后，可以对正在打印的状态进行调节，其中可以调整当前打印的温度，风扇，打印速度等。

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E6%89%93%E5%8D%B0%E8%B0%83%E6%95%B4.bmp)

* 我们增加了一些比较有特色的功能，这里有些按钮是开关功能，比如上图中的打完关机功能，当它被开启后，模型被打完后，会关机；后面还有节能模式，当开启这个功能后，会根据设置高度，当打到这个高度后，会停止对热床的加热，以达节能的目的。
* 本屏支持最多5个喷头，根据机器实际情况，可进行相应的喷头进行调整

# 四、设置
1.本屏紧紧配合Marlin固件，几乎能修改Marlin支持修改的所有参数，点击主界面上的设置按钮进入设置界面，这里分为电机设置，温度设置，多喷头设置等，如下图：

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/90%E8%AE%BE%E7%BD%AE.bmp)

2.温度设置可以修改E0的PID，热床PID，同时，可以修改预热温度等；

3.电机可以设置电机的步进参数，速度，复位偏移以及电机电流等等；

4.调平参数可修改自动调平产生的系数，这里不建议修改，它由自动调产生，如果实际特别需要，则要小心修改；

5.多喷头设置，可以修改各喷头的偏移，PID，电机系数等

6.如果使用TMC2130驱动，可修改它的电流等

7.物料设置可以修改物料直径，回抽长度，ed率等

8.系统设置，当前修改两个参数：节能高度，当打印模型高度高于此值时，热床停止加热，以达节能的目的；关机时间，当设备没有打印，用户停止对其操作后，会进行倒计时，时间超过这个值时，自动关机，这是为了使用户忘记打理机器时，会自我关机，以达节能的目的。

9.恢复出厂设置，当需要恢复出厂的参数时，点击恢复出厂设置按钮，即可恢复参数，但是，此时并未保存，如果断电或复位设备，参数将会被还原。

10.无论修改哪一项参数，点击应用，将会应用于当前开机状态的设备，一旦断电或复位，参数将被还原，只有点击设置界面的保存，才可以使参数掉电后或复位后仍然存在。

# 五、调平
1. 点击主界面调平进入调平选择界面，我们提供了两种调方法，一种是自动调平，一种是手动调平。

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/152%E8%B0%83%E5%B9%B3%E9%80%89%E6%8B%A9.bmp)

2.当第一次使用设备时，建议先手动调平，它会先复位找0点，同时清除由自动调平产生的参数，手动调平界面一共有四个调平点，分别对应打印台面的四个角，加两个Z轴控制按钮，控制调平过程中Z轴上下移动，以方便调整平台。点击四个手动调平点其中一个，喷头会移动到该点对应的位置，用手调整平台的高度，使平台能接近喷嘴的位置为止
* 所谓接近，是指能让喷头出料粘在平台上，不会堵住喷嘴，也不能粘不住，通常大约离喷紫0.5mm~0.8mm左右为佳，视喷嘴直径为准
* 手动调平Z轴上下移动是为有时候平台卡紧喷头时移动Z轴用的，手动调平不产生任何参数，也不保存任何参数，它只为手动调整平台提供方便。

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/154%E6%89%8B%E5%8A%A8%E8%B0%83%E5%B9%B3.bmp)

3.自动调平，当无法保证手动调平是真正的平的时候，可以使用自动调平，它会产生调平参数，这些参数在打印时会根据平台的高度进行补偿，从而使不平的平台，也变得平了。
* 自动调平时，用户无法干预调平过程，所以，在调平过程中，会弹出下面界面，当调平完成后，会弹出调平参数，使用户知道调整的结果

![正在调平中](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/156%E6%AD%A3%E5%9C%A8%E8%87%AA%E5%8A%A8%E8%B0%83%E5%B9%B3.bmp)

调平结束后。。。。

![结果](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E8%87%AA%E5%8A%A8%E8%B0%83%E5%B9%B3%E7%BB%93%E6%9E%9C.bmp)

# 六、物料
1.点击主界面上物料按钮，进入物料操作界面

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E7%89%A9%E6%96%99.bmp)

2.预热功能，可以快速度预热热床，喷头，这里提供了两种物料PLA和ABS的预热，当用户的物料不是这两种时，可以到设置-温度设置那里修改预热的温度，点击后，喷头与热床开始加热，如果想要冷却可到工具-冷却那里，使喷头热床不再加热；

3.自动进/退料功能，需要更换物料时，点击相应的自动进/退料按钮，设备会根据当前温度判断是否立即进/退料，当温度不够时，会自动加温，直到温度达到，则开始自动进/退料，它是连接的进/退料，如果想停下来，点击停止即可，停止后，设备不再加热，冷却下来。

# 七、高级功能
1. 关机功能
有急停的作用，设备立即关机，喷头移动到0点；
* 当正在打印时，会保存相应的参数，再断电，需要关机模块支持。

2. 断电续打
当正在打印时，突然断电，设备会记下当前的打印情况，再次上电开始机器时，会在屏幕上面弹出下面界面，提示是否从上次断电的部位继续打印，如果选择继续打印，设备将会恢复到上次打印的状态，继续打印。

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/143%E6%98%AF%E5%90%A6%E7%BB%AD%E6%89%93.bmp)

3.闲时关机
当设备处于空闲状态（没有打印，用户未操作设备）持续一定的时间（可以设置）时，设备会进行关机，在关机前的20秒，会弹出提示。

![](https://raw.githubusercontent.com/ShengzhengYang/4.3inch-3d-printer-touch-screen/master/ScreenPicture/1000%E5%85%B3%E6%9C%BA%E6%8F%90%E7%A4%BA.bmp)

