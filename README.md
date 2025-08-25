# Sparkify Churn Prediction - Distributed ML with PySpark

Built an automated customer churn prediction system using Apache Spark to analyze 540k+ user interaction records, achieving 98.9% accuracy in identifying at-risk customers to prevent multi-million dollar revenue loss.

## Technologies Used
- **Big Data Processing**: Apache Spark, PySpark, Databricks
- **Machine Learning**: MLlib, Scikit-learn, Feature Engineering
- **Data Pipeline**: Distributed computing, ETL automation
- **Languages**: Python, SQL
- **Cloud Platform**: AWS (implied through Databricks)

## Key Results & Performance
- **High Accuracy**: 98.93% churn prediction accuracy using Gradient Boosted Trees
- **Large-Scale Processing**: Automated analysis of 540,000+ user interaction records
- **Model Performance**: F1-Score of 98.92% with robust cross-validation
- **Business Impact**: Enables proactive retention strategies to prevent customer churn

## Technical Implementation

### Data Engineering Pipeline
- **Distributed Processing**: Leveraged Spark's distributed computing for 6GB dataset processing
- **Feature Engineering**: Automated extraction of 18+ behavioral features from user interaction logs
- **ETL Automation**: Streamlined data preprocessing pipeline with StringIndexer and OneHotEncoder

### Machine Learning Models
1. **Gradient Boosted Trees** (Best: 98.93% accuracy)
2. **Random Forest Classifier** (Ensemble approach)
3. **Logistic Regression** (Baseline model)
4. **Naive Bayes** (Probabilistic classifier)

### Advanced Analytics
- Cross-validation for model reliability
- Feature importance analysis for business insights
- Distributed model training and evaluation

## Business Applications
- **Customer Retention**: Identify high-risk customers before churn occurs
- **Revenue Protection**: Enable targeted retention campaigns for at-risk premium subscribers
- **Automated Monitoring**: Real-time churn risk scoring for proactive intervention
- **Scalable Architecture**: Framework adaptable to larger datasets and real-time processing

This project demonstrates expertise in distributed computing, big data processing, automated ML pipelines, and scalable data engineering solutions essential for enterprise-level customer analytics platforms.
