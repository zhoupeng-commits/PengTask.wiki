### 1、Android Log打印日志的时候，如果日志太长是打不完全的
####  经查发现，Android系统的单条日志打印长度是有限的，长度是固定的4*1024个字符长度。

所以这里我们可以对输出的信息进行分段处理，以保证输出足够的长度。
```
import android.util.Log;

/**
 * 打印日志的工具类
 *
 * @author donkor
 */
public class LogUtil {
    //规定每段显示的长度
    private static int LOG_MAXLENGTH = 2000;

    public static void e(String TAG, String msg) {
            int strLength = msg.length();
            int start = 0;
            int end = LOG_MAXLENGTH;
            for (int i = 0; i < 100; i++) {
                //剩下的文本还是大于规定长度则继续重复截取并输出
                if (strLength > end) {
                    Log.e(TAG + i, msg.substring(start, end));
                    start = end;
                    end = end + LOG_MAXLENGTH;
                } else {
                    Log.e(TAG, msg.substring(start, strLength));
                    break;
                }
        }
    }
}
```


### 2、AndroidStudio关联不上Android源码
   http://blog.csdn.net/lonewolf521125/article/details/51331084