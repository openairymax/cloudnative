# SPDX-License-Identifier: GPL-2.0-only
#
# cloudnative/CMakeLists.txt — 云原生子仓的用户态构建入口
#
# 职责：构建 CRD 校验与规划件、agentctl 命令行；lib/ 提供各件共用的
# JSON 读取件。只有 agentctl 读 [SC] 契约头，其余目标不依赖内核头。
#
# 策略：C11；-Wall -Wextra -Werror；_FORTIFY_SOURCE=2；栈保护。

cmake_minimum_required(VERSION 3.20)

project(airy_cloudnative
	VERSION 0.1.1
	LANGUAGES C
	DESCRIPTION "AirymaxOS cloudnative submodule — CRD + agentctl")

include(GNUInstallDirs)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

# ---------------------------------------------------------------------------
# [SC] 头文件引用（OS-IRON-014 / 决策 G1）
# 唯一物理宿主：kernel/include/uapi/linux/airymax/，禁止物理副本。
# 两种入口各自取头，与 system/obs/token 同构：
#
#   1. CI 门禁：先 headers_install，再把导出根经 -DAIRY_HDR_ROOT 传进来。
#   2. RPM 构建：不传变量，默认取 %prep 还原的 kernel/include/uapi，
#      并用 -idirafter 排在系统目录之后，使 linux/types.h 仍取自系统
#      UAPI——源码树的原样内核头缺 __EXPORTED_HEADERS__，直接当搜索根会
#      与 libc 的 loff_t/blkcnt_t 等定义冲突。
# ---------------------------------------------------------------------------
set(AIRY_UAPI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../kernel/include/uapi"
	CACHE PATH "[SC] 共享契约头目录")
if(DEFINED AIRY_HDR_ROOT)
	if(NOT EXISTS "${AIRY_HDR_ROOT}/linux/airymax/ipc.h")
		message(FATAL_ERROR "导出树缺少 linux/airymax/ipc.h")
	endif()
	message(STATUS "cloudnative: 使用 UAPI 导出根 ${AIRY_HDR_ROOT}")
else()
	if(NOT EXISTS "${AIRY_UAPI_DIR}/linux/airymax/ipc.h")
		message(FATAL_ERROR "找不到 [SC] 契约头: ${AIRY_UAPI_DIR}")
	endif()
	message(STATUS "cloudnative: 使用源码树契约头 ${AIRY_UAPI_DIR}")
endif()

# ---------------------------------------------------------------------------
# 编译选项（OS-STD-FMT-001/002）
# ---------------------------------------------------------------------------
add_compile_options(
	-Wall
	-Wextra
	-Werror
	-Wno-unused-parameter
	-fstack-protector-strong
	-D_FORTIFY_SOURCE=2
)

option(BUILD_TESTING "构建并注册云原生用户态测试" ON)
if(BUILD_TESTING)
	enable_testing()
endif()

add_subdirectory(lib)

add_subdirectory(agentctl)

add_subdirectory(crd)
add_subdirectory(shim)
add_subdirectory(cni)
add_subdirectory(supernode)
