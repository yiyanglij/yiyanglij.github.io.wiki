# 将String转换成base64编码
        JSONObject object = new JSONObject();
        object.put("itemId",itemId);
        object.put("type",type);
        object.put("itemString",itemString);
        String encodedStr = java.util.Base64.getEncoder().encodeToString(object.toString().getBytes());