在提issue时，请大家按照如下格式填写。
--

异常类型：app运行时异常/编译异常

手机型号：如:Nexus 5(如是编译异常，则可以不填)

手机系统版本：如:Android 5.0 (如是编译异常，则可以不填)

aceso-build插件版本：如:0.0.1

aceso-android-lib插件版本：如:0.0.1

android gradle插件版本：如:2.0.0

gradle版本：如:2.10

出错工程：宿主/fix

系统：如:Mac

堆栈：如是编译异常，请在执行gradle命令时，加上--stacktrace。如:

```
	Caused by: org.gradle.api.GradleException: instrumentJar('/Users/farmerjohn/IdeaProjects/aceso/aceso-demo/app/build/intermediates/aceso/instrument/full/release/instrument.jar') not found!
        at com.mogujie.aceso.AcesoFixPlugin.checkNecessaryFile(AcesoFixPlugin.groovy:127)
        at com.mogujie.aceso.AcesoBasePlugin$_apply_closure1.doCall(AcesoBasePlugin.groovy:56)
```


