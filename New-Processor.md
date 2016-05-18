#How to Add a new Detector Processor
This page will describe the process for adding a new Processor to the analysis. In principle, you can add a Processor to handle specific detector types, or to handle those that already exist.

To add a new detector first a class must be constructed which defines its behavior by creating a .hpp and .cpp file. For example, the following section defines a new detector class called "Template".

The hpp file should look something like
    #ifndef __TEMPLATEPROCESSOR_HPP__
    #define __TEMPLATEPROCESSOR_HPP__
    #include "EventProcessor.hpp"
    class TemplateProcessor : public EventProcessor {
    public:
        TemplateProcessor();
        ~TemplateProcessor(){};
       virtual void DeclarePlots(void);
        virtual bool PreProcess(RawEvent &event);
        virtual bool Process(RawEvent &event);
    private:
        virtual bool RetrieveData(RawEvent &event);
        virtual void AnalyzeData(RawEvent& rawev);
    };
    #endif // __TEMPLATEPROCESSOR_HPP__