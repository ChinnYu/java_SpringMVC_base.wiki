# json(ajax)
$.ajax({
                   url: '<c:url value="/user-json"></c:url>',
                   type: 'post',
                    contentType: 'application/json;charset=utf-8',//注意這裡要打
                    data: JSON.stringify(row)
                });