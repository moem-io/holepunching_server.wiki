rabbitmq이용하여 전달. byte형태로 전달되니
 RABBITMQ, Received b'1,0'
 RABBITMQ, Received b'1,270'

python에서는 .decode()로 사용하였으니 node에서도 byte를 str 등으로 변환하여 사용
첫 번째 1은 모터의 넘버의미
두 번째 값은 모터의 각도 의미
