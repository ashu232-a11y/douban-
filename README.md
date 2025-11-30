# douban-
查询豆瓣
try:
    df = pd.read_excel(io.BytesIO(uploaded[filename]))
    
    # 自动寻找 ISBN 列，假设表头包含 "ISBN" 或 "书号" 或 "条码"
    isbn_col = None
    for col in df.columns:
        if "ISBN" in str(col).upper() or "书号" in str(col) or "条码" in str(col):
            isbn_col = col
            break
    
    # 如果找不到，就默认用第一列
    if isbn_col is None:
        isbn_col = df.columns[0]
        print(f"提醒：没找到明确的ISBN列名，将默认使用第一列 '{isbn_col}' 进行查询。")
    else:
        print(f"已锁定查询列: {isbn_col}")

    # 创建结果列
    df['豆瓣评分'] = ''
    df['豆瓣匹配书名'] = '' # 方便人工核对

    total = len(df)
    print(f"共发现 {total} 本书，预计耗时 {total * 5} 秒（为了防封号，必须慢一点）...\n")

    for index, row in df.iterrows():
        keyword = str(row[isbn_col]).strip()
        
        # 进度条效果
        print(f"正在查第 {index+1}/{total} 本: {keyword} -> ", end="")
        
        if not keyword or keyword.lower() == 'nan':
            print("跳过 (空号)")
            continue

        score, title = get_douban_score(keyword)
        
        df.at[index, '豆瓣评分'] = score
        df.at[index, '豆瓣匹配书名'] = title
        
        print(f"[{score}]")
        
        # 随机等待 2-5 秒
        time.sleep(random.uniform(2, 5))

    print("\n查询完成！正在准备下载...")
    
    # 导出文件
    output_filename = '豆瓣评分结果.xlsx'
    df.to_excel(output_filename, index=False)
    files.download(output_filename)
    
except Exception as e:
    print(f"处理文件时发生错误: {e}")
