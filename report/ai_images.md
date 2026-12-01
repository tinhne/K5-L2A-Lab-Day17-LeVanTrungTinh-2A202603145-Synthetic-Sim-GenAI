# Ảnh sinh bằng AI

- Model / công cụ:
  - Sinh ảnh: **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16) chạy bằng `diffusers` trên Google Colab, GPU T4. Notebook: [scripts/colab_sd15_day17.ipynb](../scripts/colab_sd15_day17.ipynb).
  - Thông số: DPMSolverMultistepScheduler, 30 bước, guidance 7.5, kích thước 768×432. Seed cố định = 172900 + nhóm×100 + prompt×10 + lần (vd. `g1_01` seed 173000). Prompt, seed và lý do loại của từng ảnh ghi trong [ai_images/provenance.json](../ai_images/provenance.json).
  - Gán nhãn: chạy YOLO26s (COCO) để có box sơ bộ cho `person`, `car` (gộp cả truck), `bus`, bỏ box nhỏ hơn 20×20 px. Sau đó soát từng ảnh: bỏ box trùng (một xe bị gán cả `car` lẫn `bus`), sửa lớp sai (cột bị nhận là bus, xe máy bị nhận là car, tấm biển bị nhận là người), thêm vật bị sót, gắn `occluded` cho vật bị vật gần hơn che và `truncated` cho vật chạm mép ảnh. Kết quả: [ai_images/boxes.xml](../ai_images/boxes.xml), CVAT for images 1.1, task `Day17-ai-images`.
  - Giấy phép: ảnh sinh từ SD 1.5 tuân thủ CreativeML OpenRAIL-M.
- Prompt (ghi các prompt đã dùng): mỗi prompt được nối thêm đuôi `, photorealistic, natural colors, sharp focus`. Negative prompt dùng chung: `cartoon, illustration, painting, 3d render, deformed, distorted limbs, extra limbs, warped wheels, extra wheels, duplicate, blurry, low quality, text, watermark, logo, aerial view, top view, cropped`. Mỗi prompt sinh 2 seed.

  | Nhóm | Prompt |
  |---|---|
  | G1 trẻ em sau xe buýt | 1. `dashcam photo, Vietnamese residential street, child stepping out from behind a parked city bus, morning, shophouses`<br>2. `dashcam photo, Vietnam neighborhood street, schoolchild running into the road from behind a parked white bus, afternoon`<br>3. `dashcam photo, street in front of a Vietnamese school, yellow minibus parked at the curb, boy chasing a ball into the road`<br>4. `dashcam photo, Vietnamese street after rain, wet asphalt, child in a raincoat stepping out from behind a parked bus` |
  | G2 đêm mưa, người băng qua | 1. `dashcam photo, Hanoi street at night, heavy rain, pedestrian with umbrella crossing a zebra crossing, wet road reflections, headlights`<br>2. `dashcam photo, rainy night in Hanoi, person in a raincoat crossing the road, city bus at a bus stop, tail lights reflecting on wet asphalt`<br>3. `dashcam photo, night, heavy rain, two pedestrians crossing in front of a stopped bus, rain streaks in headlights, puddles`<br>4. `dashcam photo, wide Hanoi boulevard at night, rain, pedestrian in dark clothes crossing, cars ahead, wet reflections` |
  | G3 ngõ hẹp ban ngày | 1. `dashcam photo, narrow Vietnamese alley, daytime, cars parked along the wall, people walking, overhead electric wires`<br>2. `dashcam photo, narrow alley in Hanoi, parked van and sedan, children playing, elderly woman sitting by a doorway, daytime`<br>3. `dashcam photo, Saigon alley, street vendor pushing a food cart, pedestrians, small car parked on the sidewalk, sunny day`<br>4. `dashcam photo, Vietnamese market alley in the morning, many pedestrians shopping, small truck parked ahead` |
  | G4 sương mù / ngược sáng | 1. `dashcam photo, Vietnamese road in dense fog, bus and cars ahead with hazy tail lights, person on the roadside`<br>2. `dashcam photo, mountain road in northern Vietnam, thick fog, coach bus with headlights on, pedestrian walking on the shoulder`<br>3. `dashcam photo, Vietnamese city street at sunset, sun low ahead, strong backlight glare, silhouettes of pedestrians, bus and cars`<br>4. `dashcam photo, foggy morning on a Vietnamese highway, truck parked on the shoulder, person standing next to it, car ahead` |
  | G5 giờ tan tầm | 1. `dashcam photo, crowded Hanoi street at rush hour, city bus, cars, many motorbikes with riders, pedestrians on the sidewalk`<br>2. `dashcam photo, busy intersection in Ho Chi Minh City at rush hour, green city buses, taxis, pedestrians crossing`<br>3. `dashcam photo, rush hour at a Vietnamese bus stop, passengers boarding a bus, queue of cars, motorbikes`<br>4. `dashcam photo, Vietnamese city boulevard at dusk rush hour, headlights on, bus and cars in traffic, pedestrians` |

- Số ảnh sinh ra: **40** (8 ảnh/nhóm).            Số ảnh giữ lại: **23** (G1 6 · G2 4 · G3 4 · G4 4 · G5 5).
  - 10 ảnh `g*_07`, `g*_08` (seed của prompt cuối mỗi nhóm) bị bỏ vì notebook chỉ giữ tối đa 6 ảnh/nhóm.
  - 7 ảnh bị loại khi soát:
    - `g2_04`: không có người, góc máy sát mặt đường, nhòe vệt đèn.
    - `g2_05`: chỉ thấy mặt đường ướt, không có người lẫn xe.
    - `g3_03`, `g3_04`: chân dung người ngồi trước cửa, không phải góc dashcam.
    - `g4_02`, `g4_06`: ảnh phơi sáng dài kiểu nhiếp ảnh, không có vật rõ.
    - `g5_04`: nhìn từ trên cao.
  - Nhãn của 23 ảnh: 127 box, gồm `person` 80, `car` 32, `bus` 15; 25 box có `occluded`. `g4_03` và `g4_04` (đường núi sương mù, không có người hay xe) giữ lại làm ảnh nền không có box.
- Lỗi thường gặp ở ảnh AI:
  - **Không làm đúng quan hệ không gian trong prompt.** Không ảnh G1 nào có trẻ "bước ra từ sau xe buýt": trẻ đứng giữa đường còn xe buýt nằm riêng ở mép ảnh (g1_01–g1_05), và `g1_06` không có xe buýt. Ở G2, người hiếm khi đi trên vạch qua đường.
  - **Bỏ mất vật thể khi điều kiện khó.** Gặp sương mù, model chỉ vẽ cảnh: 2/4 ảnh G4 giữ lại không có xe buýt hay người, `g4_01` chỉ có hai xe con, không có xe buýt hay người. `g2_06` không có người đi bộ. Với đêm mưa, model hay ra ảnh nghệ thuật phơi sáng (vệt đèn, bokeh) thay vì ảnh dashcam; `g2_06` có xe bị nhòe thành nhiều bóng.
  - **Sai góc nhìn.** Một số ảnh thành chân dung chụp ngang tầm người (g3_03, g3_04) hoặc chụp từ trên cao (g5_04), không phải camera gắn trên xe.
  - **Phương tiện "lai", khó xếp lớp.** Xe buýt mini trông như xe van hoặc tuk-tuk (g1_01, g1_03). G5 sinh nhiều xe ba bánh kiểu tuk-tuk ít gặp ở Việt Nam (g5_05). G3 không có ô tô đỗ nào dù prompt yêu cầu (0/4 ảnh có `car`).
  - **Chi tiết méo khi nhìn gần.** Mặt và tay người, bánh xe, biển số, chữ biển hiệu đều vô nghĩa. Trong cảnh đông, người và xe máy dính vào nhau (g5_02, g5_05) nên rất khó tách box từng người.
  - **Bối cảnh rập khuôn.** Nón lá, xe máy, cờ dây xuất hiện dày đặc. Nhiều cảnh trông giống Đông Nam Á chung hơn là đường phố Hà Nội hay TP.HCM.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:**
    - Có bối cảnh Việt Nam (ngõ, chợ, xe máy, nón lá) mà lô CARLA Town03 không có.
    - Đa dạng hơn hẳn: trẻ em, người già, người che ô, nhóm đông (G5 có 7–14 người/ảnh), so với CARLA chỉ một model người áo nâu.
    - Mưa đêm nhìn thật hơn (hạt mưa, mặt đường phản chiếu ở G2), trong khi lô CARLA không thấy mưa.
    - Sinh nhanh: 40 ảnh mất khoảng 5 phút, không cần dựng bản đồ.
  - **Kém:**
    - Không có nhãn sẵn: phải gán 127 box, không có mask, visibility hay depth như CARLA, và box ở cảnh đông chưa chắc tuyệt đối.
    - Không điều khiển được bố cục: không đặt được xe buýt ở 10–12 m hay người bị che 30–70%, trong khi CARLA chỉnh bằng tham số.
    - Tỉ lệ hỏng cao: 7/30 ảnh đã xem phải loại, và nhiều ảnh giữ lại vẫn lệch prompt.
    - Độ phân giải thấp (768×432), chi tiết méo. Màu bão hoà kiểu ảnh nhiếp ảnh, không giống cảm biến dashcam thật.
    - Không có chuỗi frame liên tục.
  - **Kết luận:** dùng CARLA cho các ca cần kiểm soát hình học và nhãn chính xác; dùng ảnh AI để tăng đa dạng bối cảnh Việt Nam, nhưng phải lọc kỹ và gán nhãn lại có người kiểm tra.
