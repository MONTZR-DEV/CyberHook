# CyberHook
An advanced runtime hooking and memory manipulation framework designed specifically for the ARM64-v8A architecture on Android platforms. CyberHook bypasses modern memory integrity scanners, continuous Cyclic Redundancy Check (CRC) validation loops, and user-space API detection heuristics through dynamic virtual memory management.
## 1. Core Mechanics & Technical Architecture
### Dynamic Page Remapping (Shadow Pages)
Traditional inline hooking frameworks break code page integrity flags by writing execution detours directly inside the original shared object, exposing the process to memory mapping inspection. CyberHook prevents this by instantiating an isolated, anonymous file descriptor via memfd_create. It clones the native execution page into an unmonitored shadow space, applies modifications locally, and shifts the memory translation layout via a fixed shared map. Execution flow tracking is sustained seamlessly by trapping execution through SIGSYS exception handling.
### Direct Software Interrupts (Stealth Syscalls)
To prevent detection from automated traps or hooks set by system integrity checks on user-space libraries (such as system libc wrappers for mprotect), CyberHook features a low-level assembly execution layer. It transfers arguments directly into physical ARM64 registers (X0 through X8) and calls a software interrupt (svc #0). This switches the context to kernel mode without leaving detectable stack footprints in intermediate runtime wrappers.
## 2. API Reference & Code Implementation
### setup_syscall_hook
Registers the core real-time SIGSYS kernel signal routing matrix. This routine must be called precisely once at the earliest phase of your binary initialization pipeline.
```cpp
#include "cyberhook.h"

void OnModuleLoad() {
    // Registers the global signal handling infrastructure
    setup_syscall_hook();
}

```
### cyber_remap_hook
Diverts the execution control loop dynamically at runtime without modifying physical bytes inside the target library page boundaries. Returns a valid execution trampoline to invoke the native unhooked code block.
```cpp
#include "cyberhook.h"

// Definition to store the original function pointer template
void* (*oProcessEvent)(void* thiz, void* function, void* params) = nullptr;

// Custom detour function implementation
void* hkProcessEvent(void* thiz, void* function, void* params) {
    // Custom filtering code logic is executed here securely
    return oProcessEvent(thiz, function, params);
}

void DeployInterception() {
    uintptr_t base_address = GetLibBase("libUE4.so");
    if (base_address) {
        uintptr_t target_offset = base_address + 0x85A4BCC;
        
        // Attaching the hook with a unique token identifier (0x7777)
        oProcessEvent = (decltype(oProcessEvent))cyber_remap_hook(
            (void*)target_offset, 
            (void*)&hkProcessEvent, 
            0x7777
        );
    }
}

```
### patch_str
Executes a thread-safe single-instruction patch (4 bytes) at a targeted library location using basic user-space memory modification wrappers.
```cpp
#include "cyberhook.h"

void ApplyMemoryPatch() {
    // Overwrites the target offset with an unconditional ARM64 BR/RET sequence
    patch_str("libUE4.so", 0x3A1B4C, 0xD65F03C0);
}

```
### syscall_str
Modifies data or instruction attributes through raw assembly context translation via direct kernel system execution routines, completely bypassing active user-space security filters.
```cpp
#include "cyberhook.h"

void ApplyStealthPatch() {
    // Injects an unconditional return configuration through low-level assembly registers
    syscall_str("libUE4.so", 0x4F2A10, 0x52800000);
}

```
## 3. Structural Build Configuration (Android.mk)
To link libcyberhook.a statically into an active project utilizing the Android NDK compilation system, construct your build manifest layout according to the following schema:
```make
LOCAL_PATH := $(call my-dir)

# Register the Prebuilt Static Library Artifact
include $(CLEAR_VARS)
LOCAL_MODULE    := cyberhook_static
LOCAL_SRC_FILES := libcyberhook.a
include $(PREBUILT_STATIC_LIBRARY)

# Main Native Project Compilation Rules
include $(CLEAR_VARS)
LOCAL_MODULE    := CyberStealthModule
LOCAL_SRC_FILES := main.cpp

LOCAL_CFLAGS    := -std=c++17 -O2 -Wall
LOCAL_LDLIBS    := -llog
LOCAL_STATIC_LIBRARIES := cyberhook_static

include $(BUILD_SHARED_LIBRARY)

```
## 4. التوثيق الفني باللغة العربية (Arabic Documentation)
### آلية المعالجة الهندسية للذاكرة
تم تصميم إطار عمل CyberHook لتوفير حلول برمجية منخفضة المستوى من خلال التعامل المباشر مع سجلات معمارية ARM64 على نظام أندرويد. تفيد هذه المعمارية في تخطي بوابات الفحص الأمني المستمر وتكامل الذاكرة الحية. بدلاً من الحقن المباشر في صفحات الذاكرة الرسمية، تقوم المكتبة بنسخ الصفحة المستهدفة إلى مساحة ذاكرة مجهول ومعزولة كلياً، وتمرير التعليمات المصححة عبر إشارات النواة من نوع SIGSYS، مما يحمي الكود من الكشف الرقمي.
### مراجع الواجهة البرمجية وأمثلة الاستخدام الفعلي
#### أ. تهيئة مستمع الإشارات العام (setup_syscall_hook)
يجب استدعاء هذه الدالة لمرة واحدة فقط عند بدء تشغيل الموديول من خيط الإقلاع، وذلك لتجهيز نظام استقبال الخطافات عتادياً.
```cpp
#include "cyberhook.h"

void OnInit() {
    setup_syscall_hook();
}

```
#### ب. اعتراض تدفق التعليمات الصامت (cyber_remap_hook)
تعمل على قنص تنفيذ دالة اللعبة ديناميكياً دون المساس بكتل الذاكرة الفيزيائية الأصلية، وتعيد مؤشر نقل (Trampoline) يمثل البنية الأساسية للدالة الأصلية لمواصلة التنفيذ بسلام.
```cpp
#include "cyberhook.h"

void* (*oProcessEvent)(void* thiz, void* function, void* params) = nullptr;

void* hkProcessEvent(void* thiz, void* function, void* params) {
    return oProcessEvent(thiz, function, params);
}

void StartStealthHook() {
    uintptr_t base = GetLibBase("libUE4.so");
    if (base) {
        oProcessEvent = (decltype(oProcessEvent))cyber_remap_hook(
            (void*)(base + 0x85A4BCC), 
            (void*)&hkProcessEvent, 
            0x1337 // معرّف فريد خاص بنظام التوجيه الحالي لعدم تداخل الخيوط
        );
    }
}

```
#### ج. التعديل القياسي للتعليمات (patch_str)
تقوم باستبدال تعليمة برمجية واحدة بمساحة 4 بايت وتصفير خطوط المعالج المخبئية تلقائياً لضمان الاستقرار.
```cpp
#include "cyberhook.h"

void DeployPatch() {
    patch_str("libUE4.so", 0x3A1B4C, 0xD65F03C0);
}

```
#### د. التعديل الصامت عالي الأمان عبر النواة (syscall_str)
حقن وتغيير خصائص الصفحة البرمجية بالاعتماد على سطر أسمبلي مباشر يخاطب النواة عبر سجلات المعالج دون العبور بالدوال الوسيطة المخترقة.
```cpp
#include "cyberhook.h"

void DeployStealth() {
    syscall_str("libUE4.so", 0x4F2A10, 0x52800000);
}

```
## 5. Critical Engineering Constraints
 1. **Execution Invariant:** The function setup_syscall_hook() must register its runtime signal routing subsystems globally before calling any dynamic memory remapping routines through cyber_remap_hook.
 2. **Identifier Uniqueness:** The parameter syscall_id correlates directly with the ARM64 CPU execution register X8. Ensure absolute token uniqueness across every single functional detour to prevent structural core memory context faults.
