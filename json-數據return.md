步驟
1.引包
2.配置注解
   @ResponseBody
   
***


@ResponseBody
    @RequestMapping(value = "/user/users-json", method = RequestMethod.GET)
    public Collection<User> listjson(){

        return userDao.getAll();


    }



***

***
# 注意: spring4.3.3+jackson2.1 版本衝突,不相容jackson2.1,調整到jackson2.7就好了
