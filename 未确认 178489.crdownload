#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Cpk计算器 - Streamlit Cloud部署版本
一键部署到Streamlit Cloud的精简版本

部署步骤：
1. 创建GitHub仓库
2. 上传此文件 + requirements.txt
3. 访问 share.streamlit.io 部署
"""

import streamlit as st
import numpy as np
import plotly.graph_objects as go
from typing import List, Union
import io


# ============== 核心计算函数 ==============

def calculate_cpk(
    data: List[Union[int, float]],
    usl: float,
    lsl: float,
    sample_std: bool = True
) -> dict:
    """
    计算Cpk及相关统计指标
    
    Args:
        data: 样本数据列表
        usl: 上限规格
        lsl: 下限规格
        sample_std: 是否使用样本标准差（分母为n-1）
    
    Returns:
        包含Cpk及统计指标的字典
    """
    
    if not data:
        raise ValueError("数据不能为空")
    
    if usl <= lsl:
        raise ValueError(f"上限规格({usl})必须大于下限规格({lsl})")
    
    data_array = np.array(data, dtype=float)
    
    n = len(data_array)
    mean = np.mean(data_array)
    std = np.std(data_array, ddof=1 if sample_std else 0)
    data_min = np.min(data_array)
    data_max = np.max(data_array)
    data_range = data_max - data_min
    median = np.median(data_array)
    
    if std == 0:
        cpu = float('inf') if usl > mean else 0
        cpl = float('inf') if mean > lsl else 0
        cpk = min(cpu, cpl)
    else:
        cpu = (usl - mean) / (3 * std)
        cpl = (mean - lsl) / (3 * std)
        cpk = min(cpu, cpl)
    
    return {
        'cpk': cpk,
        'cpu': cpu,
        'cpl': cpl,
        'mean': mean,
        'std': std,
        'min': data_min,
        'max': data_max,
        'range': data_range,
        'median': median,
        'n': n
    }


def calculate_cp(data: List[Union[int, float]], usl: float, lsl: float, sample_std: bool = True) -> float:
    """计算Cp"""
    data_array = np.array(data, dtype=float)
    std = np.std(data_array, ddof=1 if sample_std else 0)
    if std == 0:
        return float('inf')
    return (usl - lsl) / (6 * std)


def interpret_cpk(cpk_value: float) -> tuple:
    """解释Cpk值"""
    if cpk_value < 1.0:
        return "过程能力不足", "🔴", "#FF4444"
    elif cpk_value < 1.33:
        return "过程能力尚可", "🟡", "#FFAA00"
    elif cpk_value < 1.67:
        return "过程能力良好", "🟢", "#44AA44"
    elif cpk_value < 2.0:
        return "过程能力优秀", "🔵", "#4444FF"
    else:
        return "过程能力卓越", "🟣", "#AA44AA"


def create_histogram_with_specs(data, usl, lsl, mean, std):
    """创建带规格线的直方图"""
    fig = go.Figure()
    
    # 直方图
    fig.add_trace(go.Histogram(
        x=data,
        name='数据分布',
        marker_color='#3498db',
        opacity=0.7,
        nbinsx=30
    ))
    
    # 添加正态分布曲线
    x_range = np.linspace(min(data) - std, max(data) + std, 100)
    y_normal = (1 / (std * np.sqrt(2 * np.pi))) * np.exp(-0.5 * ((x_range - mean) / std) ** 2)
    y_normal_scaled = y_normal * len(data) * (max(data) - min(data)) / 30
    
    fig.add_trace(go.Scatter(
        x=x_range,
        y=y_normal_scaled,
        mode='lines',
        name='正态分布',
        line=dict(color='#e74c3c', width=2)
    ))
    
    # 添加规格线
    fig.add_vline(x=usl, line_dash="dash", line_color="red", 
                  annotation_text=f"USL={usl}", annotation_position="top right")
    fig.add_vline(x=lsl, line_dash="dash", line_color="red",
                  annotation_text=f"LSL={lsl}", annotation_position="top left")
    fig.add_vline(x=mean, line_dash="dot", line_color="green",
                  annotation_text=f"均值={mean:.3f}", annotation_position="top")
    
    fig.update_layout(
        title='数据分布与规格限',
        xaxis_title='测量值',
        yaxis_title='频数',
        showlegend=True,
        height=400
    )
    
    return fig


def create_control_chart(data, usl, lsl, mean):
    """创建控制图"""
    fig = go.Figure()
    
    x_values = list(range(1, len(data) + 1))
    
    # 数据点
    fig.add_trace(go.Scatter(
        x=x_values,
        y=data,
        mode='lines+markers',
        name='测量值',
        line=dict(color='#3498db'),
        marker=dict(size=8)
    ))
    
    # 规格线
    fig.add_hline(y=usl, line_dash="dash", line_color="red",
                  annotation_text=f"USL={usl}")
    fig.add_hline(y=lsl, line_dash="dash", line_color="red",
                  annotation_text=f"LSL={lsl}")
    fig.add_hline(y=mean, line_dash="dot", line_color="green",
                  annotation_text=f"均值={mean:.3f}")
    
    fig.update_layout(
        title='测量值控制图',
        xaxis_title='样本序号',
        yaxis_title='测量值',
        showlegend=True,
        height=350
    )
    
    return fig


# ============== Streamlit 应用界面 ==============

def main():
    # 页面配置
    st.set_page_config(
        page_title="Cpk过程能力计算器",
        page_icon="📊",
        layout="wide",
        initial_sidebar_state="expanded"
    )
    
    # 标题
    st.title("📊 Cpk 过程能力指数计算器")
    st.markdown("---")
    
    # 侧边栏
    with st.sidebar:
        st.header("⚙️ 参数设置")
        
        # 规格限输入
        usl = st.number_input("上限规格 (USL)", value=11.0, step=0.1, format="%.4f")
        lsl = st.number_input("下限规格 (LSL)", value=9.0, step=0.1, format="%.4f")
        
        st.markdown("---")
        
        # 标准差类型
        std_type = st.radio(
            "标准差计算方式",
            ["样本标准差 (n-1)", "总体标准差 (n)"],
            index=0,
            help="样本标准差适用于抽样数据，总体标准差适用于全量数据"
        )
        sample_std = std_type == "样本标准差 (n-1)"
        
        st.markdown("---")
        
        # 使用说明
        with st.expander("📖 使用说明"):
            st.markdown("""
            **Cpk计算公式：**
            - Cpk = min(Cpu, Cpl)
            - Cpu = (USL - μ) / (3σ)
            - Cpl = (μ - LSL) / (3σ)
            
            **Cpk评价标准：**
            - Cpk < 1.0：过程能力不足 🔴
            - 1.0 ≤ Cpk < 1.33：过程能力尚可 🟡
            - 1.33 ≤ Cpk < 1.67：过程能力良好 🟢
            - 1.67 ≤ Cpk < 2.0：过程能力优秀 🔵
            - Cpk ≥ 2.0：过程能力卓越 🟣
            """)
    
    # 主内容区
    col1, col2 = st.columns([1, 1])
    
    with col1:
        st.subheader("📥 数据输入")
        
        # 数据输入
        data_input = st.text_area(
            "输入数据（用逗号、空格或换行分隔）",
            value="10.2, 10.5, 10.3, 10.1, 10.4, 10.6, 10.2, 10.3, 10.5, 10.4",
            height=150,
            help="示例：10.2, 10.5, 10.3 或每行一个数值"
        )
        
        # 解析数据
        data = []
        try:
            data_str = data_input.replace('\n', ',').replace(' ', ',')
            data = [float(x.strip()) for x in data_str.split(',') if x.strip()]
        except:
            st.error("数据格式错误，请检查输入")
        
        # 显示数据统计
        if data:
            st.info(f"已加载 {len(data)} 个数据点")
    
    with col2:
        st.subheader("📈 计算结果")
        
        if data and usl > lsl:
            try:
                # 计算Cpk
                result = calculate_cpk(data, usl, lsl, sample_std)
                cp = calculate_cp(data, usl, lsl, sample_std)
                
                # 获取评价
                interpretation, emoji, color = interpret_cpk(result['cpk'])
                
                # 主要指标卡片
                st.markdown(f"""
                <div style="background-color: {color}20; padding: 20px; border-radius: 10px; text-align: center;">
                    <h2 style="margin: 0; color: {color};">Cpk = {result['cpk']:.4f}</h2>
                    <h3 style="margin: 10px 0 0 0;">{emoji} {interpretation}</h3>
                </div>
                """, unsafe_allow_html=True)
                
                st.markdown("---")
                
                # 详细统计
                col_a, col_b, col_c = st.columns(3)
                with col_a:
                    st.metric("样本数量 (n)", result['n'])
                    st.metric("平均值", f"{result['mean']:.4f}")
                    st.metric("标准差", f"{result['std']:.4f}")
                
                with col_b:
                    st.metric("Cp", f"{cp:.4f}")
                    st.metric("Cpu", f"{result['cpu']:.4f}")
                    st.metric("Cpl", f"{result['cpl']:.4f}")
                
                with col_c:
                    st.metric("最小值", f"{result['min']:.4f}")
                    st.metric("最大值", f"{result['max']:.4f}")
                    st.metric("极差", f"{result['range']:.4f}")
                
            except Exception as e:
                st.error(f"计算错误：{str(e)}")
        elif usl <= lsl:
            st.error("上限规格必须大于下限规格")
        else:
            st.info("请输入数据后开始计算")
    
    # 图表展示
    if data and usl > lsl:
        st.markdown("---")
        st.subheader("📊 可视化分析")
        
        tab1, tab2 = st.tabs(["分布图", "控制图"])
        
        with tab1:
            fig_hist = create_histogram_with_specs(data, usl, lsl, result['mean'], result['std'])
            st.plotly_chart(fig_hist, use_container_width=True)
        
        with tab2:
            fig_control = create_control_chart(data, usl, lsl, result['mean'])
            st.plotly_chart(fig_control, use_container_width=True)
    
    # 页脚
    st.markdown("---")
    st.markdown("""
    <div style="text-align: center; color: #888;">
        <p>Cpk 过程能力指数计算器 | 基于Python + Streamlit开发</p>
        <p>公式：Cpk = min((USL-μ)/(3σ), (μ-LSL)/(3σ))</p>
    </div>
    """, unsafe_allow_html=True)


if __name__ == "__main__":
    main()
