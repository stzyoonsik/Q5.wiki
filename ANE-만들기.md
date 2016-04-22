+ AlertFunction.java
~~~
package com.yoonsik.extensions;

import com.adobe.fre.FREContext;
import com.adobe.fre.FREFunction;
import com.adobe.fre.FREInvalidObjectException;
//import com.adobe.fre.FREInvalidObjectException;
import com.adobe.fre.FREObject;
//import com.adobe.fre.FRETypeMismatchException;
//import com.adobe.fre.FREWrongThreadException;
import com.adobe.fre.FRETypeMismatchException;
import com.adobe.fre.FREWrongThreadException;

import android.app.Activity;
import android.app.AlertDialog;
import android.content.DialogInterface;

public class AlertFunction implements FREFunction {
	private Activity activity;

	public FREObject call(FREContext arg0, FREObject[] arg1) {
		// TODO Auto-generated method stub
		activity = arg0.getActivity();
		CharSequence message = "";
		try {
			message = arg1[0].getAsString();
		} catch (IllegalStateException e) {
			// TODO: handle exception
			e.printStackTrace();
		} catch (FRETypeMismatchException e) {
			// TODO: handle exception
			e.printStackTrace();
		} catch (FREInvalidObjectException e) {
			// TODO: handle exception
			e.printStackTrace();
		} catch (FREWrongThreadException e) {
			// TODO: handle exception
			e.printStackTrace();
		}
		DialogSimple();
		return null;
	}

	public void DialogSimple() {
		AlertDialog.Builder alt_bld = new AlertDialog.Builder(activity);
		alt_bld.setMessage("Do you want to close this window ?").setCancelable(false)
				.setPositiveButton("Yes", new DialogInterface.OnClickListener() {
					public void onClick(DialogInterface dialog, int id) {
						// Action for 'Yes' Button
						activity.onBackPressed();
					}
				}).setNegativeButton("No", new DialogInterface.OnClickListener() {
					public void onClick(DialogInterface dialog, int id) {
						// Action for 'NO' Button
						dialog.cancel();
					}
				});
		AlertDialog alert = alt_bld.create();
		// Title for AlertDialog
		alert.setTitle("종료");
		// Icon for AlertDialog
		// alert.setIcon(R.drawable.icon);
		alert.show();
	}
}
~~~

+ SelectImageFunction.java
~~~
package com.yoonsik.extensions;

import com.adobe.fre.FREContext;
import com.adobe.fre.FREFunction;
import com.adobe.fre.FREInvalidObjectException;
import com.adobe.fre.FREObject;
import com.adobe.fre.FRETypeMismatchException;
import com.adobe.fre.FREWrongThreadException;
import com.adobe.fre.FREArray;

import android.app.Activity;
import android.app.AlertDialog;
import android.content.DialogInterface;
import android.widget.Toast;

public class SelectImageFunction implements FREFunction {
	private FREContext _context;
	private String[] _imageName;

	@Override
	public FREObject call(FREContext arg0, FREObject[] arg1) {
		// TODO Auto-generated method stub
		_context = arg0;
		
		try {
			_imageName = new String[(int)((FREArray)arg1[0]).getLength()];
			
			for(int i=0; i < ((FREArray)arg1[0]).getLength(); ++i)
        	{	
        		
				_imageName[i] = ((FREArray)arg1[0]).getObjectAt(i).getAsString();
        	}
			
			
			
		} catch (IllegalStateException e) {
			// TODO: handle exception
			e.printStackTrace();
		} catch (FREInvalidObjectException e) {
			// TODO: handle exception
			e.printStackTrace();
		} catch (FREWrongThreadException e) {
			// TODO: handle exception
			e.printStackTrace();
		} catch (IllegalArgumentException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (FRETypeMismatchException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

		AlertDialog.Builder builder = new AlertDialog.Builder(_context.getActivity());
		builder.setItems(_imageName, new DialogInterface.OnClickListener() {
			public void onClick(DialogInterface dialog, int whichButton) {
				// 각 리스트를 선택했을때				
				
				_context.dispatchStatusEventAsync("selectImage", _imageName[whichButton]);
			}
		});
		builder.show();
		return null;
	}

	
}
~~~

+ ToastFunction.java
~~~
package com.yoonsik.extensions;

import android.widget.Toast;

import com.adobe.fre.FREContext;
import com.adobe.fre.FREFunction;
import com.adobe.fre.FREInvalidObjectException;
import com.adobe.fre.FREObject;
import com.adobe.fre.FRETypeMismatchException;
import com.adobe.fre.FREWrongThreadException;
 
public class ToastFunction implements FREFunction {
 
    @Override
    public FREObject call(FREContext arg0, FREObject[] arg1) {
        // TODO Auto-generated method stub
        CharSequence message = "";
        try {
            message = arg1[0].getAsString();
        } catch (IllegalStateException e) {
            // TODO: handle exception
            e.printStackTrace();
        } catch (FRETypeMismatchException e) {
            // TODO: handle exception
            e.printStackTrace();
        } catch (FREInvalidObjectException e) {
            // TODO: handle exception
            e.printStackTrace();
        } catch (FREWrongThreadException e) {
            // TODO: handle exception
            e.printStackTrace();
        }
        Toast.makeText(arg0.getActivity(), message, Toast.LENGTH_SHORT).show();
        return null;
    }
 
}
~~~

+ YoonsikContext.java
~~~
package com.yoonsik.extensions;
import java.util.HashMap;
import java.util.Map;
 
import com.adobe.fre.FREContext;
import com.adobe.fre.FREFunction;
 
public class YoonsikContext extends FREContext {
 
    @Override
    public void dispose() {
        // TODO Auto-generated method stub
 
    }
 
    @Override
    public Map<String, FREFunction> getFunctions() {
        // TODO Auto-generated method stub
        Map<String, FREFunction> map = new HashMap<String, FREFunction>();
        map.put("toast", new ToastFunction());
        map.put("alert", new AlertFunction());
        map.put("selectImage", new SelectImageFunction());
        return map;
    }
 
}
~~~

+YoonsikExtension.java
~~~
package com.yoonsik.extensions;
import com.adobe.fre.FREContext;
import com.adobe.fre.FREExtension;
 
 
public class YoonsikExtension implements FREExtension {
 
    @Override
    public FREContext createContext(String arg0) {
        // TODO Auto-generated method stub
        return new YoonsikContext();
    }
 
    @Override
    public void dispose() {
        // TODO Auto-generated method stub
 
    }
 
    @Override
    public void initialize() {
        // TODO Auto-generated method stub
 
    }
 
}
~~~


이클립스에서 위의 안드로이드 프로젝트를 .jar 로 export 한다.
air에서 Flex Library Project를 만든다.


+ YoonsikExtension.as
~~~
package com.yoonsik
{
	import flash.events.StatusEvent;
	import flash.external.ExtensionContext;
	
	public class YoonsikExtension
	{
		private var _context:ExtensionContext;
		private var _imageSelected:Function;
		
		public function YoonsikExtension()
		{
			try
			{
				if(!_context)
					_context = ExtensionContext.createExtensionContext("com.yoonsik.YoonsikExtension",null);
				if(_context)
					_context.addEventListener(StatusEvent.STATUS, onStatusHandle);
				
			} 
			catch(e:Error) 
			{
				trace(e.message);
			}
		}
		
		public function onStatusHandle(event:StatusEvent):void
		{
			trace(event);
			// process event data
			trace(event.code);
			trace(event.level);
			_imageSelected(event.level as String);
		}
		
		public function toast(message:String):void
		{
			_context.call("toast",message);
		}
		public function alert(message:String):void
		{
			_context.call("alert", message);
		}
		public function selectImage(imageArray:Array, resultFunc:Function):void
		{
			_imageSelected = resultFunc;
			_context.call("selectImage", imageArray);
		}
		
		
	}
}
~~~


+ extension.xml
~~~
<?xml version="1.0" encoding="UTF-8"?>
<extension xmlns="http://ns.adobe.com/air/extension/3.1">
    <id>com.yoonsik.YoonsikExtension</id>
    <versionNumber>1.0.0</versionNumber>
    <platforms>
        <platform name="Android-ARM">
            <applicationDeployment>
                <nativeLibrary>YoonsikExtension.jar</nativeLibrary>
                <initializer>com.yoonsik.extensions.YoonsikExtension</initializer>
                <finalizer>com.yoonsik.extensions.YoonsikExtension</finalizer>
             </applicationDeployment>
        </platform>
    </platforms>
</extension>
~~~

+ build.xml
~~~
<?xml version="1.0" encoding="UTF-8"?>
<project name="Build ANE" default="all">
     
    <target name="all" >
        <property name="SDK_PATH" value="C:/Program Files/Adobe/Adobe Flash Builder 4.7 (64 Bit)/sdks/4.6.0"></property>
        <property name="ADT" value="${SDK_PATH}/lib/adt.jar"></property>
         
        <unzip src="bin/YoonsikExtension.swc" dest="bin"></unzip>     
 
        <java jar="${ADT}" dir="bin" fork="true" output="build.log">
            <arg value="-package"></arg>
            <arg value="-target"></arg>
            <arg value="ane"></arg>
            <arg value="YoonsikExtension.ane"></arg>
            <arg value="extension.xml"></arg>
            <arg line="-swc YoonsikExtension.swc"/>
            <arg line="-platform Android-ARM library.swf YoonsikExtension.jar"/>
        </java>       
    </target> 
</project>
~~~


## extension.xml, YoonsikExtension.swc, YoonsikExtension.jar을 한데(bin 폴더) 두고 build.xml 을 디버그한다.
# 이 과정이 끝나고나면 ane 파일을 생성한다.
