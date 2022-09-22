# HashMap의 동시성
HashMap 클래스를 보면 synchronized 키워드가 존재하지 않음. 
이러한 이유로 성능은 가장 빠르나 Multi-Thread 환경에서 사용할 수 없음.

HashMap의 put() 메소드를 사용할 때, 내부적으로 많은 작업들이 일어남. 
이 때, 누군가가 get() 을 호출하게 되면 이전 put()의 작업이 완료되지 않았기 때문의 온전하지 않은 get()을 호출.
따라서 병렬적으로 수행되어 성능이 떨어질지라도, 공유 자원에 적합한 대안을 찾아야 함.

``` java
    @Test
    @DisplayName("멀티스레드 환경에서의 hashMap 동시성 테스트 실패")
    public void hashMapConcurrency() throws InterruptedException {
        HashMap<String, User> HashMapUsers = new HashMap<>();
        int numberOfThreads = 1000;
        ExecutorService service = Executors.newFixedThreadPool(10);
        CountDownLatch latch = new CountDownLatch(numberOfThreads);

        for (int i = 0; i < numberOfThreads; i++) {
            service.execute(() -> {
                User user = new User(UUID.randomUUID().toString(), "password", "name", "email");
                HashMapUsers.put(user.getUserId(), user);
                latch.countDown();
            });
        }
        latch.await();

        assertEquals(1000, HashMapUsers.size());
    }
```
* 위의 테스트 코드를 실행할 경우, 테스트가 실패하며 size 개수는 테스트마다 달라짐.

# ConcurrentHashMap
HashMap을 Multi-thread 환경에서 사용할 수 있도록 나온 클래스.
ConcurrentHashMap의 클래스 내부를 살펴보면 읽기 작업에는 여러 쓰레드가 동시에 읽을 수 있지만, 쓰기 작업에는 특정 세그먼트 or 버킷에 대한 Lock을 사용한다는 것을 알 수 있음.
``` java
    @Test
    @DisplayName("멀티스레드 환경에서의 concurrentHashMap 동시성 테스트 성공")
    public void concurrentHashMapConcurrency() throws InterruptedException {
        ConcurrentHashMap<String, User> concurrentHashMapUsers = new ConcurrentHashMap<>();
        int numberOfThreads = 1000;
        ExecutorService service = Executors.newFixedThreadPool(10);
        CountDownLatch latch = new CountDownLatch(numberOfThreads);

        for (int i = 0; i < numberOfThreads; i++) {
            service.execute(() -> {
                User user = new User(UUID.randomUUID().toString(), "password", "name", "email");
                concurrentHashMapUsers.put(user.getUserId(), user);
                latch.countDown();
            });
        }
        latch.await();

        assertEquals(1000, concurrentHashMapUsers.size());
    }
```
* put()에 대한 동시성 테스트 통과
* 읽기 작업 ( get() ) 에는 동기화가 적용되지 않으므로 가장 최근에 완료된 업데이트 작업의 결과가 반영됨