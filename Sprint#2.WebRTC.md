![image](https://newconcepttechnologies.com/assets/images/rtc-colla.png)


## Главное, что отличает noSkype от обычного чата - это возможность видеозвонка.
Технология webRTC, позволяет отправлять изображение от одного клиента к другому не передавая изображение на сервер, при этом клиенты видят друг друга в режиме максимально приближенному к реальному времени.

**getUserMedia()** - метод, с помощью которого можно получить доступ к камере и к микрофону, он работает только в безопасном контексте, т.е. если открывать страницу через 
* localhost
* file:///
* https://

Получить сертификат https можно только если есть домен, без домена можно использовать только самоподписанный сертификат.

## Настройка HTTPS сервера

### Главные шаги (ubuntu 18.04):
1. установка nginx
    * $ sudo apt install nginx
2. перемещаем дефолтный конфиг в наш репозиторий
    * $ sudo mv /etc/nginx/sites-available/default ~viki/noSkype/nginx_conf
3. в каталоге /etc/nginx/sites-available/ устанавливаем ссылку на наш файл
    * $ sudo ln -s ~viki/noSkype/nginx_conf
4. удаляем еще один дефолтный конфиг, устанавливая ссылку уже на тот файл-ссылку, что мы оставили в sites-available
    * $ cd ../sites-enabled/
    * $ sudo rm default 
    * $ sudo ln -s /etc/nginx/sites-available/nginx_conf 
5. перезагружаем nginx
    * $ sudo service nginx restart
6. конфигу, лежащему в нашем каталоге даём права на работу
    * $ cd ~/noSkype/
    * $ sudo chown viki: nginx_conf 
7. приводим файл к такому виду :
```
server {
	listen 80 default_server;
	listen [::]:80 default_server;

	# SSL configuration
        listen 443 ssl default_server;
	include snippets/snakeoil.conf;

	location / {
          proxy_pass http://localhost:8080;
	}
}
```
8. еще раз перезапускаем nginx (можно с помощью команды reload)
    * $ sudo service nginx reload

*Если что-то не получилось сразу, то лучше всего выполнить полную очистку компьютера от nginx: https://catethysis.ru/nginx-full-reinstall/*

### Готово!

Соединение до сих пор не защищенное, так как сертификат недействительный, но уже есть доступ к камере и микрофону.


## Видео чат

Используя технологию webRTC можно передавать не только **текст** но и **изображение** с камеры, и **звук** с микрофона.

![image](https://xvp.akamaized.net/assets/ru/customer_tools/webrtc_leak/what-is-webrtc-7df5c50f862da5b28f77c27d1837139e7a79e604d12ae8adf8803ad17ac0d1d4.png)

### Для начала нужно приконектиться к сигнальному серверу - ScaleDrone. 

Сигнальный сервер — это координирующий центр WebRTC, который обеспечивает коммуникацию между клиентами, инициализацию и закрытие соединения, отчеты об ошибках.
```
const drone = new ScaleDrone;
```
### Затем создаем комнату, имя комнаты == имени пользователя. 
Договоримся, что будем использовать имя комнаты того, кому звоним, соответственно, когда мы ждем звонка, то оставляем имя комнаты своим.
```
let name = $("#name").html();
if (!location.hash) {
    location.hash = name.toString();
}
const roomHash = location.hash;
```

*Подключиться к одной комнате одновременно могут только два пользователя*

### Функция отправки сообщения:
```
    function send(message) {
      drone.publish({
        room: roomName,
        message
      });
    }
```

### При переходе на страницу начинается соединение:
Кандидаты на соединение добавляются в список, и, когда кто-либо из них включает видеосвязь или отправляет текст, то этот поток автоматически отправляется к другому кандидату, вот как это происходит:
```
function initialize(isOfferer) {peerConnection = new RTCPeerConnection(configuration);

  // «onicecandidate» уведомляет нас, когда агенту ICE необходимо доставить
  // сообщение другому узлу через сервер сигнализации
  peerConnection.onicecandidate = event => {
    if (event.candidate) {
      send({'candidate': event.candidate});
    }
  };

  // Если пользователь является оферентом, пусть событие 'gotiationneeded'создает предложение
  if (isOfferer) {
    peerConnection.onnegotiationneeded = () => {
      peerConnection.createOffer().then(localDescCreated).catch(onError);
    }
  }

  // Когда приходит удаленный поток, отобразите его в элементе #remoteVideo
  peerConnection.ontrack = event => {
    const stream = event.streams[0];
    if (!remoteVideo.srcObject || remoteVideo.srcObject.id !== stream.id) {
      remoteVideo.srcObject = stream;
    }
  };

  navigator.mediaDevices.getUserMedia({
    audio: true,
    video: true,
  }).then(stream => {
    // Показать ваше локальное видео в элементе #localVideo
    localVideo.srcObject = stream;
    // Добавьте ваш поток для отправки на одноранговый узел
    stream.getTracks().forEach(track => peerConnection.addTrack(track, stream));
  }, onError);

  // Прослушайте данные сигнализации от Scaledrone
  room.on('data', (message, client) => {
    // Сообщение отправлено нами
    if (client.id === drone.clientId) {
      return;
    }

    if (message.sdp) {
      // Это вызывается после получения предложения или ответа от другого партнера
      peerConnection.setRemoteDescription(new RTCSessionDescription(message.sdp), () => {
        // При получении предложения отвечаем на него
        if (peerConnection.remoteDescription.type === 'offer') {
          peerConnection.createAnswer().then(localDescCreated).catch(onError);
        }
      }, onError);
    } else if (message.candidate) {
      // Добавить нового кандидата ICE в описание удаленного соединения
      peerConnection.addIceCandidate(
        new RTCIceCandidate(message.candidate), onSuccess, onError
      );
    }
  });
}
```
*Примечание: не все браузеры поддерживают технологию webRTC (подробная информация есть в документации к webRTC).*

