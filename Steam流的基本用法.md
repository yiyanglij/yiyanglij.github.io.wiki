#  Stream.map() 
## 将得到的所有ID收集起来,成一个新的List集合保存到另一个stream流保存起来
        List<Long> labelIdList=couponLabelList.stream().map(CouponLabel::getLabelId).distinct().collect(Collectors.toList());
 
   