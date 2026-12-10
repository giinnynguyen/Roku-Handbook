Time estimate: 4 hours

Brightscript là scripting language cho các thiết bị TV. Brightscript là ngôn ngữ dynamic typing (giống JS), type của variable được xác định ở runtime. Điều này sẽ giúp prototype nhanh hơn nhưng bắt buộc phải luôn luôn check invalid, nếu ko sẽ crash app.
File extension của Brightscript là .brs

Post này chỉ liệt kê 1 số syntax hay dùng, bạn đọc cần practice và đọc ở document để quen syntax.

Khai báo function: Có 2 kiểu: sub vs function

sub
  print “Hello world”
end sub
function hello as string
    return “hello world”
end function
Dùng sub thì ngầm hiểu là trả về void, còn function luôn phải ghi rõ ra kiểu trả về. Nên dùng function và khai báo kiểu trả về là void thay cho sub để consistent trong dự án.

function hello() as void
    print “Hello world”
end function
Create Object
Class name luôn bắt đầu bằng “ro”, vd roMessagePort với roUrlTransfer là 2 class built-in dùng cho việc tạo HTTP request.

port = CreateObject("roMessagePort")
request = CreateObject("roUrlTransfer")
node = CreateObject("roSGNode", "ContentNode") 
“roClassName” là built-in class của Roku, các phương thức của các class này có document tại trang chủ Roku. Còn custom component thì có thể tạo bằng CreateObject(“roSGNode”, “ComponentName”), phương thức và biến của custom component thì khai báo thông qua interface.

JSON
ParseJSON convert string sang AA (hoặc array), còn FormatJSON thì ngược lại convert JSON sang string.

HTTP
roUrlTransfer là object để handle HTTP/HTTPS, object này là bất đồng bộ. Đầu tiên cần setMessagePort (port này dùng để listen khi có event trả về), sau khi setMessagePort thì call hàm AsyncGetToString(), và đợi event được trả về.

Note: code call http là bất đồng bộ, nên phải được viết ở trong 1 task thread. Không call GetToString() hay wait() ở render thread, điều này sẽ gây ra rendervouz không tốt cho performance

Code snippet call a http: BrightScript call a http request => code này nên viết ở trong 1 task thread

Reference
+ Có thể practice brightscript thông qua online environment: https://brsfiddle.net/
+ Brightscript documentation: https://developer.roku.com/dev/docs/brightscript-language-reference

Example:
1. Write a function that accepts an AA and prints each key-value pair using a for each loop.

function printAA(aa as object) as void
    for each item in aa
        ? item, ":", aa[item]
    end for
end function
printAA({"key1": "Value1", "key2": "Value2", "key3": "Value3"})
2.