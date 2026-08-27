- Đảm bảo 1 instance dùng chung cho toàn app như logger, configuration, database 
- Create constructor with private access modifier 
private Logger(){

}

Nếu không:

new Logger();

vẫn tạo object được.

2. Static instance

Giữ object duy nhất:

private static Logger instance;
3. Public method lấy instance
public static Logger getInstance(){

    return instance;
}

# # cách implement: 
1. eager singleton: tạo object ngay khi class được load 
public class Logger {

    private static final Logger INSTANCE = new Logger();

    private Logger(){}


    public static Logger getInstance(){
        return INSTANCE;
    }
}
2. Bill Pugh Singleton: chỉ tạo object khi gọi tới 
public class Logger {


    private Logger(){}


    private static class Holder {

        static final Logger INSTANCE = new Logger();

    }


    public static Logger getInstance(){

        return Holder.INSTANCE;

    }

}
3. Enum singleton: java tự đảm bảo 
public enum Logger {

    INSTANCE;

    public void log(String msg){

    }

}