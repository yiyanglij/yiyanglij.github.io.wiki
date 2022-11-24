# 1：增加shiro相关依赖
     <dependency>
            <groupId>org.apache.shiro</groupId>
            <artifactId>shiro-spring-boot-web-starter</artifactId>
            <version>1.4.0</version>
        </dependency>
# 2：自定义Realm继承AuthorizingRealm
## 实现两个方法doGetAuthorizationInfo和doGetAuthenticationInfo
### doGetAuthorizationInfo： 该方法用于定义用户在shiro中的安全权限,也就是说我们可以在这个方法中告诉shiro当前登录的用户具有访问哪些路径或资源的权限；
      @Override
      protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals) {
        String username  =(String) getAvailablePrincipal(principals);
        User user = userService.selectByUserName(username);
        //查询用户对应的角色信息
        List<Role> roleList=roleService.selectRoleList(user.getUid());
        SimpleAuthorizationInfo info=new SimpleAuthorizationInfo();

        //系统角色
        //        Set<String> roles=new HashSet<>();
        //        //角色所用户的权限
        //        Set<String> permissions=new HashSet<>();
        for(Role role:roleList){
            info.addRole(role.getRname());
        //            roles.add(role.getRname());
            List<Permission> permissionList=permissionService.selectPermissionList(role.getRid());
            for(Permission permission:permissionList){
                info.addStringPermission(permission.getPname());
         //                permissions.add(permission.getPname());
            }
        //            info.setRoles(roles);
        //            info.setStringPermissions(permissions);
        }



       //        String username  =(String) getAvailablePrincipal(principals);
       //        //系统角色
       //        Set<String> roles=new HashSet<>();
       //        roles.add("超级管理员");
       //        //角色所用户的权限
       //        Set<String> permissions=new HashSet<>();
       //        //这里定义了一个list的权限，这个可以不一定要这样写，只要跟后面再controller中的注解一致即可
       //        permissions.add("admin:shiro:list");
       //        //为当前用户添加角色和权限
       //        SimpleAuthorizationInfo info=new SimpleAuthorizationInfo();
       //        info.setRoles(roles);
       //        info.setStringPermissions(permissions);

        return info;
    }
### doGetAuthenticationInfo：该方法用于校验当前登录请求的账号和密码是否正确；
       @Override
       protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException {
        //方法1：获取登陆人账号
        String name = token.getPrincipal().toString();
        //这里强转的类型不一定要是UsernamePasswordToken ，具体要看你在登录接口中所传的对象类型
        //方法2：获取登陆人账号
        UsernamePasswordToken usernamePasswordToken=  (UsernamePasswordToken)token;
        String username = usernamePasswordToken.getUsername();
        //判断内容是否为空
        User user=userService.selectByUserName(username);
        if(user==null){
            throw new AccountException("用户名不能为空");
        }
        //这里有三个参数，第一个是账号，第二个是密码，第三个是用户名
        //这里的密码需要传递用户的正确密码，这样shiro才能帮我们做校验
        SimpleAuthenticationInfo simpleAuthenticationInfo=new SimpleAuthenticationInfo(username,user.getUpwd(),getName());

        return simpleAuthenticationInfo;
       }
# 3：将我们自定义的realm和securityManager加入到spring容器中
      @Configuration
      public class ShiroConfig {
      //配置realm
      @Bean
      public Realm realm(){
        return  new LoginAuthorizingRealm();
      }
      @Bean
      public ShiroFilterFactoryBean shiroFilterFactoryBean(SecurityManager securityManager){
        ShiroFilterFactoryBean shiroFilterFactoryBean=new ShiroFilterFactoryBean();
        shiroFilterFactoryBean.setSecurityManager(securityManager);
        //过滤器规则
        Map<String,String> filterChainDefinitionMap=new LinkedHashMap<>();
        filterChainDefinitionMap.put("/admin/login","anon");
        filterChainDefinitionMap.put("/admin/unAuth","anon");
        filterChainDefinitionMap.put("/admin/401","anon");
        filterChainDefinitionMap.put("/**","authc");
		//这里定义用户未认证时跳转的路径
        shiroFilterFactoryBean.setLoginUrl("/admin/401");
        //这里是用户登录成功后跳转的路径
        shiroFilterFactoryBean.setSuccessUrl("/admin/index");
        //这里是用户没有访问权限跳转的路径
        shiroFilterFactoryBean.setUnauthorizedUrl("/admin/unAuth");
        shiroFilterFactoryBean.setFilterChainDefinitionMap(filterChainDefinitionMap);
        return shiroFilterFactoryBean;
     }
      //    将realm加入管理器中
      @Bean(name="securityManager")
       public DefaultWebSecurityManager defaultWebSecurityManager(){
        DefaultWebSecurityManager defaultWebSecurityManager=new DefaultWebSecurityManager();
        defaultWebSecurityManager.setRealm(realm());
        return defaultWebSecurityManager;
     }


      }
