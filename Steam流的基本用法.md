#  Stream.map() 它把一个Stream转换为另一个Stream收集起来
## 相关代码
        List<Long> labelIdList=couponLabelList.stream().map(CouponLabel::getLabelId).distinct().collect(Collectors.toList());
### 
   将获取的所有ID获取,再去重复收集起来,成一个新的List集合