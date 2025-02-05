# 1️⃣ 예약 신청

## 문제
예약 신청을 하면 대체로 약 10초 정도 걸립니다. <br>
다른 기능보다 예외 처리할 사항이 많아 조회 쿼리가 자주 실행되었으며, 이로 인해 중복 쿼리가 발생하는 문제가 생겼습니다.

```
Hibernate: 
    select
        u1_0.id,
        u1_0.created_at,
        u1_0.email,
        u1_0.image_url,
        u1_0.is_deleted,
        u1_0.name,
        u1_0.password,
        u1_0.role,
        u1_0.updated_at 
    from
        user u1_0 
    where
        (
            u1_0.is_deleted = 0
        ) 
        and u1_0.email=?
Hibernate: 
    select
        p1_0.id,
        p1_0.close_at,
        p1_0.created_at,
        p1_0.is_deleted,
        p1_0.max_quantity,
        p1_0.open_at,
        p1_0.leisure_product_id,
        p1_0.updated_at 
    from
        product_part p1_0 
    where
        (
            p1_0.is_deleted = 0
        ) 
        and p1_0.id=? 
        and p1_0.leisure_product_id=?
2025-02-05T22:33:52.782+09:00  INFO 17152 --- [travel-shooting] [nio-8080-exec-1] c.e.t.r.service.ReservationService       : lock 시도: lock:reservation:2025-02-19:partId_4
2025-02-05T22:33:52.784+09:00  INFO 17152 --- [travel-shooting] [nio-8080-exec-1] c.e.t.r.service.ReservationService       : lock 획득 성공: lock:reservation:2025-02-19:partId_4
Hibernate: 
    select
        u1_0.id,
        u1_0.created_at,
        u1_0.email,
        u1_0.image_url,
        u1_0.is_deleted,
        u1_0.name,
        u1_0.password,
        u1_0.role,
        u1_0.updated_at 
    from
        user u1_0 
    where
        (
            u1_0.is_deleted = 0
        ) 
        and u1_0.email=?
Hibernate: 
    select
        r1_0.id 
    from
        reservation r1_0 
    where
        r1_0.user_id=? 
        and r1_0.reservation_date=? 
        and r1_0.is_deleted=? 
    limit
        ?
Hibernate: 
    select
        coalesce(sum(r1_0.head_count),?) 
    from
        reservation r1_0 
    where
        r1_0.product_part_id=? 
        and r1_0.reservation_date=? 
        and r1_0.is_deleted=?
Hibernate: 
    select
        p1_0.id,
        p1_0.address,
        p1_0.leisure_company_id,
        p1_0.created_at,
        p1_0.description,
        p1_0.is_deleted,
        p1_0.name,
        p1_0.price,
        p1_0.sale_end_at,
        p1_0.sale_start_at,
        p1_0.updated_at 
    from
        leisure_product p1_0 
    where
        p1_0.id=? 
        and (
            p1_0.is_deleted = 0
        )
Hibernate: 
    insert 
    into
        reservation
        (created_at,head_count,is_deleted,product_part_id,reservation_date,status,total_price,updated_at,user_id) 
    values
        (?,?,?,?,?,?,?,?,?)
2025-02-05T22:33:52.803+09:00  INFO 17152 --- [travel-shooting] [nio-8080-exec-1] c.e.t.r.service.ReservationService       : unlock 성공: lock:reservation:2025-02-19:partId_4
Hibernate: 
    insert 
    into
        notification
        (created_at,domain_type,fk_id,is_deleted,notification_type,status,subject,user_id) 
    values
        (?,?,?,?,?,?,?,?)
Hibernate: 
    select
        c1_0.id,
        c1_0.created_at,
        c1_0.description,
        c1_0.is_deleted,
        c1_0.name,
        c1_0.updated_at,
        u1_0.id,
        u1_0.created_at,
        u1_0.email,
        u1_0.image_url,
        u1_0.is_deleted,
        u1_0.name,
        u1_0.password,
        u1_0.role,
        u1_0.updated_at 
    from
        leisure_company c1_0 
    left join
        user u1_0 
            on u1_0.id=c1_0.user_id 
            and (
                u1_0.is_deleted = 0
            ) 
    where
        c1_0.id=? 
        and (
            c1_0.is_deleted = 0
        )
Hibernate: 
    insert 
    into
        notification
        (created_at,domain_type,fk_id,is_deleted,notification_type,status,subject,user_id) 
    values
        (?,?,?,?,?,?,?,?)
```

|9.29초|
|---|
| <img src="https://github.com/user-attachments/assets/7aef418b-0ae8-4c40-9775-c008685c97cb" weight="700px" height="600px"> |

|7.54초|
|---|
| <img src="https://github.com/user-attachments/assets/0fe65eab-69ed-4ae5-8a7f-287585d78d82" weight="700px" height="600px"> |

|9.57초|
|---|
| <img src="https://github.com/user-attachments/assets/371c0dc9-f712-44fa-b5ef-9c48a42207b7" weight="700px" height="600px"> |

|10.63초|
|---|
| <img src="https://github.com/user-attachments/assets/a1cab815-ebfb-4208-b206-11c4bc80d34c" weight="700px" height="600px"> |

|9.25초|
|---|
| <img src="https://github.com/user-attachments/assets/2003f158-039c-46d1-811a-686697f2020c" weight="700px" height="600px"> |

## 수정 사항

**1. 중복된 User 조회 쿼리 제거**
- 기존에는 processReservation()에서 userService.findAuthenticatedUser()를 호출
- createReservation()에서 userService.findAuthenticatedUser()를 먼저 호출하고, processReservation()에 전달하여 중복 조회 방지
```
@Slf4j
@Service
@RequiredArgsConstructor
public class ReservationService {
...
    @Transactional
    public ReservationResDto createReservation(Long productId, Long partId, LocalDate reservationDate, Integer headCount) {
        User user = userService.findAuthenticatedUser();
        Part part = partService.findPartByIdAndProductId(partId, productId);

        if (part == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "해당 상품에 대한 일정이 존재하지 않습니다.");
        }

        String lockKey = LockKeyUtil.getReservationLockKey(reservationDate, part.getId());
        RLock lock = redissonClient.getLock(lockKey);
        log.info("lock 시도: {}", lockKey);

        try {
            boolean available = lock.tryLock(Const.RESERVATION_LOCK_WAIT_TIME, Const.RESERVATION_LOCK_LEASE_TIME, TimeUnit.SECONDS);

            if (!available) {
                throw new ResponseStatusException(HttpStatus.CONFLICT, "현재 예약 요청이 많아 다시 시도해 주세요.");
            }

            log.info("lock 획득 성공: {}", lockKey);
            return processReservation(part.getProduct(), part, reservationDate, headCount, user);
        } catch (InterruptedException e) {
            throw new RuntimeException("예약 도중 오류가 발생했습니다.");
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
                log.info("unlock 성공: {}", lock.getName());
            } else {
                log.warn("unlock 시도: lock을 소유하지 않음: {}", lock.getName());
            }
        }
    }
...
}
```
```
Hibernate: 
    select
        u1_0.id,
        u1_0.created_at,
        u1_0.email,
        u1_0.image_url,
        u1_0.is_deleted,
        u1_0.name,
        u1_0.password,
        u1_0.role,
        u1_0.updated_at 
    from
        user u1_0 
    where
        (
            u1_0.is_deleted = 0
        ) 
        and u1_0.email=?
```