# 目录
- [0x00 前言](#1)
- [0x01 需求分析](#2)
- [0x02 流程介绍](#3)
- [0x03 工程实现](#4)
- [0x04 效果展示](#5)
- [0x05 总结](#6)

## <span id="1">0x00 前言</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;随着企业不断发展壮大，业务迭代更新周期缩短，安全团队介入时间也被大大压缩。为应对这一挑战，尽可能早的暴漏出潜在的安全问题，陌陌安全团队通过充分调研分析后落地了一款JetBrains家族IDE插件oxpecker，用于开发阶段代码及三方组件安全扫描。本次分享将围绕oxpecker插件展开。

## <span id="2">0x01 需求分析</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;专业的事应交由专业的人去做，那么白盒扫描结果审查及确定三方组件是否存在已知安全漏洞也应由安全人员完成，所以IDE插件的作用也就明确了，即不影响开发人员开发工作的前提下，自动采集所需信息上传给安全团队进行分析。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;基于此，IDE插件需求如下：





&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;其次，采集数据需求如下：
- 私有仓库地址 address <br>
用以拉取代码，交由白盒工具扫描。
- 当前开发分支 currentBranch <br>
用以拉取代码，交由白盒工具扫描。
- 当前代码修订版本 currentRevision <br>
用以避免数据重复提交;标识分支扫描进度。
- 三方组件 require <br>
用于三方组件安全扫描，确保开发阶段不引入存在已知安全漏洞的三方组件。
- 用户标识 user <br>
获取git config user.name 、git config user.email信息，白盒或三方组件扫描到安全问题时，能够快速定位开发人员。
- 开发语言 language <br>
根据三方组件信息获取来源判定，用以指定白盒扫描工具扫描规则。

## <span id="3">0x02 流程介绍</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;开发人员通过私有插件库安装IDE插件。在开发人员无感知的情况下，项目打开、项目关闭、分支切换动作发生时，插件自动确定远程服务器可达后，采集项目仓库地址、分支、三方组件、用户标识等信息通过API提交给远程服务端并存储。服务端根据配置，如计划任务等，开始白盒及三方组件安全扫描并把扫描结果统一展示。安全人员审查到安全问题时，可通过获取到的用户标识反馈给开发人员，跟踪安全问题处理进展。流程如下图所示：
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;通过维护项目仓库地址与三方组件的对应关系，当三方组件漏洞爆发时，如Fastjson RCE，安全团队可快速响应，通过检索数据库快速定位哪些项目及其分支受危险三方组件影响，推动业务方紧急升级。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;需要强调的是，本阶段的白盒扫描将不同于嵌入上线流程中的白盒扫描，前者自定义的扫描规则应该向安全编码规范靠拢，除了发现真实存在的安全漏洞外，还应发现潜在的不符合安全编码规范的代码，如对拼接SQL语句的检测，不管是否存在防护SQL Injection的逻辑，均应避免此类情况存在，防止因内部开发人员互相拷贝代码导致安全问题出现。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;除此之外，在项目设计阶段做威胁建模时，安全团队通过识别潜在的安全风险并提供相应的缓解措施，如安全组件的引入（[PHP SDK](https://github.com/momosecurity/rhizobia_P.git) 、[Java SDK](https://github.com/momosecurity/rhizobia_J.git)） ，那么该阶段白盒扫描时也应加入相应的扫描逻辑，确定安全措施的实际实施情况，有助于避免上线流程中安全问题检出，降低后续维护成本。

## <span id="4">0x03 工程实现</span>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在工程实现时，为了确保插件尽可能大的兼容性，保证开发人员安装插件时不出现兼容性问题，不使用JetBrains家族IDE已知的不再支持的API。
#### 1、项目打开、项目关闭、分支切换动作监控
```
public class OxpeckerProjectComponent implements ProjectComponent {
    private final Project project;
    private final String name = "OxpeckerProjectComponent";
    private VirtualFileListener virtualFileListener;
    public OxpeckerProjectComponent(final Project project) {
        this.project = project;
    }
    @Override
    public void initComponent() {
        this.virtualFileListener = new VirtualFileListener() {
            @Override
            public void contentsChanged(@NotNull VirtualFileEvent event) {
                if (project.isDisposed()) {
                    return;
                }
                if (!event.getFile().getPath().endsWith(".git/HEAD")) {
                    return;
                }
                //分支切换
                InformationExtractAndSendUtil.send(project, "ChangeBranch");
            }
        };
    }
    /**
     * project打开
     */
    @Override
    public void projectOpened() {
        VirtualFileManager.getInstance().addVirtualFileListener(this.virtualFileListener);
        InformationExtractAndSendUtil.send(project, "ProjectOpen");
    }
    /**
     * project 关闭
     */
    @Override
    public void projectClosed() {
        InformationExtractAndSendUtil.send(project, "ProjectClose");
    }
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;依赖于JetBrains家族IDE为每一个project实例创建Project级别的ProjectComponent，在整个ProjectComponent的生命周期内，通过实现projectOpened、projectClosed方法，在项目打开、关闭时自动提取所需信息并上传。
在projectOpened阶段添加对.git/HEAD文件的监听器，当IDE工具为打开状态时，不管是通过IDE提供功能还是通过控制台等切换分支，一旦.git/HEAD文件内容发生变化，即分支切换，自动提取并提交信息。

#### 2、信息提取
##### A、GIT相关信息提取
```
VirtualFile virtualFileGit = root.findChild(".git");
if (virtualFileGit == null) {
    return requestParameterBean;
}
GitRepository gitRepository = GitRepositoryImpl.getInstance(root, virtualFileGit, project, false);
if (gitRepository == null) {
    return requestParameterBean;
}
String currentBranchName = gitRepository.getCurrentBranch().getName();
String currentRevision = gitRepository.getCurrentRevision();
String gitAddress = GitUtil.getDefaultRemote(gitRepository.getRemotes()).getFirstUrl();
//修改为所需的内部仓库地址
if (!gitAddress.contains("github.com")) {
    return requestParameterBean;
}

if (gitAddress.startsWith("http") && gitAddress.contains("@")) {
    gitAddress = gitAddress.split("://")[0] + "://" + gitAddress.split("@")[1];
}

String user = GitConfigUtil.getValue(project, root, "user.name") + ":" + GitConfigUtil.getValue(project, root, "user.email");
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;项目根目录下存在.git目录时，获得GitRepository实例，提取仓库地址、当前分支名、当前修订版本信息。对于获取的仓库地址，形如
```
http(s)://username:password@xxx.com/xxx.git
```
时，
重组仓库地址，剔除用户名、密码信息。同时从GIT全局配置里获取user.name和user.email。
##### B、composer.json文件三方组件信息提取
```
/**
 * 获取composer依赖
 *
 * @param project
 * @return
 */
public static String getRequirementFromPHP(Project project) {
    VirtualFile root = project.getWorkspaceFile().getParent().getParent();
    String require = "";
    VirtualFile virtualFileComposer = root.findFileByRelativePath("composer.json");
    if (virtualFileComposer != null) {
        try {
            JsonObject jsonObject = new JsonParser().parse(new String(virtualFileComposer.contentsToByteArray())).getAsJsonObject();
            if (jsonObject != null && jsonObject.get("require") != null) {
                require = jsonObject.get("require").toString();
            }
        } catch (Exception e) {
            //todo
        }
    }
    return require;
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;获取PhpStorm加载项目根目录下composer.json文件的require节点内容。<br>
##### C、maven三方组件信息提取
```
/**
 * 获取maven依赖
 *
 * @param project
 * @return
 */
public static String getRequirementFromJava(Project project) {
    Library[] libraries =  ProjectLibraryTable.getInstance(project).getLibraries();

    Map<String, String> requirement = new HashMap<>();
    for (Library library : libraries) {
        String[] strings = library.getName().split(":");
        String groupId = strings[1];
        groupId = groupId.replace(" ", "");
        String artifactId = strings[2];
        String version = strings[3];
        requirement.put(groupId + ":" + artifactId, version);
    }
    return new Gson().toJson(requirement);
}
```


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;当IntelliJ IDEA完成对maven项目加载时，可通过ProjectLibraryTable实例获取当前项目所需的三方组件信息。

#### 3、信息提交
```
/**
 * 发送数据
 *
 * @param project         打开的项目
 * @param requestParamter 指定url的请求参数
 */
private static void sendGitInformation(Project project, String requestParamter, String sign) {

    Task.Backgroundable task = new Task.Backgroundable(project, "Information send", true) {
        @Override
        public void run(@NotNull ProgressIndicator indicator) {
            String param = String.format("param=%s&sign=%s", requestParamter, sign);
            //修改为实际上传地址
            HttpRequestUtil.sendPost("http://web.local.com", param);
        }
    };
    task.queue();
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;把请求发送加入到IDE后台线程任务（Task.Backgroundable）队列中完成。<br>
#### 4、其他工作
##### A、插件加载环境判断
```java
public static String getRequirement(Project project) {
    String require = "";
    ApplicationInfo applicationInfo = ApplicationInfo.getInstance();
    String versionName = applicationInfo.getVersionName();
    if ("IntelliJ IDEA".equalsIgnoreCase(versionName)) {
        require = getRequirementFromJava(project) + "&&&java";
    }
    if ("PhpStorm".equalsIgnoreCase(versionName)) {
        require = getRequirementFromPHP(project) + "&&&php";
    }
    return require;
}
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;根据插件加载环境，指定不同的三方组件获取逻辑及项目开发语言。<br>
##### B、避免信息重复提交
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;为了保证不重复提交信息，持久化保存当前项目修订版本号（currentRevision）及三方组件（require）的md5值：
```java
@State(
        name = "OxpeckerProjectConfig",
        storages = {@Storage(file = "/OxpeckerProjectConfig.xml")}
)
public class OxpeckerProjectConfig implements PersistentStateComponent<OxpeckerProjectConfig> {
    private String currentRevision = "";
    private String require = "";
    public String getCurrentRevision() {
        return currentRevision;
    }
    public void setCurrentRevision(String currentRevision) {
        this.currentRevision = currentRevision;
    }
    public String getRequire() {
        return require;
    }
    public void setRequire(String require) {
        this.require = require;
    }
    @Override
    public OxpeckerProjectConfig getState() {
        return this;
    }
    @Override
    public void loadState(OxpeckerProjectConfig state) {
        XmlSerializerUtil.copyBean(state, this);
    }
}
```
在每次发送信息前校验存储的项目修订版本号与三方组件的md5值与当前均不相同时，才会提交。<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;持久化存储信息保存在当前项目根目录的.idea/ OxpeckerProjectConfig.xml文件中，示例如下：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project version="4">
  <component name="OxpeckerProjectConfig">
    <option name="currentRevision" value="6a7df5dcc11a3345b500e87df74b2153148ba9c9" />
    <option name="require" value="e425cb1d904c9a57c06ede3c27c24f08" />
  </component>
</project>
```

##### C、服务可达性判断	
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;同时，还加入了简单判断内网服务是否可达的逻辑：
```
//修改为实际地址
String response = HttpRequestUtil.sendGet("http://web.local.com", "");
if (response.isEmpty()) {
    return;
}
```
在内网服务不可达时，终止提交。

## <span id="5">0x04 效果展示</span>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;插件提交信息示例如下：
```
POST /ideplugin/upload/ HTTP/1.1
accept: */*
connection: close
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS ) Gecko/20100101 Momo/1.0
Host: web.local.com
Content-type: application/x-www-form-urlencoded
Content-Length: 3102

param={"source":"ProjectOpen","user":"thecastle:iicoming@hotmail.com","currentRevision":"6a7df5dcc11a3345b500e87df74b2153148ba9c9","currentBranch":"dev","address":"https://github.com/iicoming/SSM.git","require":"{\"org.slf4j:slf4j-api\":\"1.7.6\",\"io.netty:netty\":\"3.7.0.Final\",\"jline:jline\":\"0.9.94\",\"net.jpountz.lz4:lz4\":\"1.2.0\",\"org.scala-lang:scala-library\":\"2.11.5\"}","language":"java"}&sign=f5ae0776dbdb1dd934cc9116ea7a5b07
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;服务端接收数据效果如下：


 
## <span id="6">0x05 总结</span> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;本文通过介绍JetBrains家族IDE插件oxpecker的流程及实现，提供了一种保证代码安全的思路，为业内同行新增一个参考案例。目前项目已开源，[github](https://github.com/momosecurity/rhizobia_P.git)。

