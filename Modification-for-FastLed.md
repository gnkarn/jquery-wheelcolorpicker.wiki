      case 'hsv%':
				result = "hsv(" + 
					Math.round(color.h * 255) + "," + 
					Math.round(color.s * 255) + "," + 
					Math.round(color.v * 255) + ")";
				break;


this is in order to adapt the output to hsv values form 0-255 ,
direclty compatible with fastled .